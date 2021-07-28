# Packaging Souffle

## How it works

On each release, a GitHub workflow is triggered and:

1. Generates a package for each platform and architecture combination.
2. Uploads the generated package to PackageCloud.

## Explanation of GitHub Workflow

The GiHub workflow that is triggered on each release is located in `.github/workflows/create-packages.yml`.

A job has been created for each OS and architecture combination that is currently supported. For the purposes of this demonstration, we will use Ubuntu 21.04 64bit as an example.

Below is the job configuration for Ubuntu 21.04 64bit; however, the structure of the configuration for all the other operating systems is identical.

```yaml
jobs:
  Package-Ubuntu-2104-64bit:
    strategy:
      fail-fast: false
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2
        with:
          fetch-depth: 0
      - name: Package souffle
        uses: ./.github/actions/create-package/ubuntu/21.04/64bit/
        with:
          package_cloud_api_key: ${{ secrets.PACKAGECLOUD_TOKEN }}
```

The following is a brief explanation of the configuration:

- All GitHub jobs run on `ubuntu-latest` job-runners. However, this is not a requirement since the build and packaging process occurs entirely within a Docker container. Therefore, this configuration option can be changed to any operating system that supports and runs Docker. At the time of writing, GitHub Actions can be run on the following platforms, which all support Docker:
    - Ubuntu 20.04 (our selection)
    - Ubuntu 18.04
    - Windows Server 2016 and 2019
    - MacOS Big Sur and Catalina
- The first step of our job is to clone the repository via the `actions/checkout@v2` action, with a `fetch-depth` of `0`. A `fetch-depth` of `0` means that we are fetching all history for all branches and tags. This configuration option is necessary to obtain the release version information of our GitHub project, which is used in the later steps by `CMake` to automatically detect and configure the release version of the generated package.
- The second step of our job is to run a private GitHub action located in `./.github/actions/create-package/ubuntu/21.04/64bit/`. Each combination of operating system and architecture should have a corresponding private GitHub action located in their own directory. Note that we pass a required `package_cloud_api_key` argument to our private GitHub action. This argument corresponds to the `PAKCAGECLOUD_TOKEN` secret that needs to be configured via the GitHub for the Souffle repository.
    - This can be done in Souffle's GitHub repo by going to `Settings` → `Secrets` → `New repository secret` and then creating a new `PACKAGECLOUD_TOKEN` variable that corresponds to the PackageCloud API token that will be used to upload the packages.

## Explanation of GitHub Private Action

The YAML configuration file for the private GitHub action that is located in `./.github/actions/create-package/ubuntu/21.04/64bit/` for Ubuntu 21.04 64bit is shown below:

```yaml
name: Package for Ubuntu 21.04 64bit
description: Package for Ubuntu 21.04 64bit
inputs:
  package_cloud_api_key:
    description: 'Package Cloud API Key'
    required: true
    default: ''
runs:
  using: 'docker'
  image: 'Dockerfile'
  args:
    - ${{ inputs.package_cloud_api_key }}
```

The following is a brief explanation of the private GitHub action:

- The action specifies that a variable called `package_cloud_api_key` must be provided as an input. The default value is just an empty string.
- The action simply runs a Dockerfile located in the same directory as this configuration file and passes the `package_cloud_api_key` variable as an argument to the Dockerfile. Note that each combination of operating system and architecture should have its own corresponding Dockerfile.

## Explanation of Dockerfile

The Dockerfile that the above private GitHub action runs is shown below:

```yaml
FROM ubuntu:21.04

ARG DEBIAN_FRONTEND=noninteractive

# Create a souffle directory
WORKDIR /souffle

# Install souffle build dependencies
RUN apt-get update && \
	apt-get -y install \
	bash-completion \
	sudo \
	autoconf \
	automake \
	bison \
	build-essential \
	clang \
	doxygen \
	flex \
	g++ \
	git \
	libffi-dev \
	libncurses5-dev \
	libtool \
	libsqlite3-dev \
	make \
	mcpp \
	python \
	sqlite \
	zlib1g-dev \
	cmake

# For CMakeLists.txt to figure out the specific version of Ubuntu
RUN apt-get -y install lsb-release

# Install dependencies for packagecloud CLI
RUN apt-get -y install ruby-full
RUN sudo gem install package_cloud

# Copy everything into souffle directory
COPY . .

ENV DOMAIN_SIZE "64bit"
ENV PKG_EXTENSION ".deb"
ENV PKG_CLOUD_OS_NAME "ubuntu/hirsute"

ENTRYPOINT [".github/actions/create-package/entrypoint.sh"]
```

We first specify the operating system and architecture we are building the package for. In our case, this is specified using the following for Ubuntu 21.04 64bit.

```docker
FROM ubuntu:21.04
```

The following line simply allows us to run `apt-get` commands non-interactively.

```docker
ARG DEBIAN_FRONTEND=noninteractive
```

We then create a working directory called `souffle` in the root directory.

```docker
WORKDIR /souffle
```

We then install all the build dependencies of Souffle. Note that if there are any new dependencies that are introduced in the future, this part must be updated for every Dockerfile.

```docker
# Install souffle build dependencies
RUN apt-get update && \
	apt-get -y install \
	bash-completion \
	sudo \
	autoconf \
	automake \
	bison \
	build-essential \
	clang \
	doxygen \
	flex \
	g++ \
	git \
	libffi-dev \
	libncurses5-dev \
	libtool \
	libsqlite3-dev \
	make \
	mcpp \
	python \
	sqlite \
	zlib1g-dev \
	cmake

# For CMakeLists.txt to figure out the specific version of Ubuntu
RUN apt-get -y install lsb-release
```

I opted for the above method of installing dependencies instead of using a bash script like the one below (which is located in `./sh/setup/install_ubuntu_deps.sh`) as I wanted to leverage Docker's build cache system during development of the Dockerfile.

```bash
#!/bin/sh

apt-get update -q
apt-get install -y -q autoconf automake bash-completion bison build-essential clang debhelper default-jdk-headless devscripts doxygen fakeroot flex g++ gdb git graphviz libffi-dev libncurses5-dev libsqlite3-dev libtool make mcpp pkg-config python3-dev sqlite swig zlib1g-dev cmake
```

We then had to install the dependencies for the `package_cloud` CLI tool as well as the CLI tool itself.

```docker
RUN apt-get -y install ruby-full
RUN sudo gem install package_cloud
```

We then copy the contents of our project into the `/souffle` directory of the Docker container:

```docker
COPY . .
```

Finally, we specify the environment variables that will be used within the following `[entrypoint.sh](http://entrypoint.sh)` script.

- `DOMAIN_SIZE` should correspond to the architecture of the operating system. Accepted values are "64bit" or "32bit".
- `PKG_EXTENSION` should correspond to the extension of the package that will be generated via `CMake`. Examples of values include ".deb" or ".rpm".
- `PKG_CLOUD_OS_NAME` should correspond to the name of the operating system we wish to upload the package for. This `<OS name>/<Version name>` combination must be supported by PackageCloud.

```docker
ENV DOMAIN_SIZE "64bit"
ENV PKG_EXTENSION ".deb"
ENV PKG_CLOUD_OS_NAME "ubuntu/hirsute"

ENTRYPOINT [".github/actions/create-package/entrypoint.sh"]
```

## Explanation of `[entrypoint.sh](http://entrypoint.sh)`

The `[entrypoint.sh](http://entrypoint.sh)` script that is run by the Dockerfile is shown below and is common to all Dockerfiles. The environment variables such as `DOMAIN_SIZE`, `PKG_EXTENSION` and `PKG_CLOUD_OS_NAME` specified in the Dockerfile above are all used in script as shown below. 

```bash
#!/bin/sh

PACKAGE_CLOUD_API_KEY="$1"

# Run the build command
case "$DOMAIN_SIZE" in
  	"64bit")
		cmake -S . -B ./build -DSOUFFLE_DOMAIN_64BIT=ON
    ;;

  	"32bit")
		cmake -S . -B ./build
    ;;
esac

# Create the package
cmake --build ./build --parallel "$(nproc)" --target package

cd build

# Upload the package to packagecloud.io
PACKAGECLOUD_TOKEN="$PACKAGE_CLOUD_API_KEY" package_cloud push souffle-lang/souffle-test/$PKG_CLOUD_OS_NAME "$(ls *$PKG_EXTENSION | head -n1)"
```

We first save the `package_cloud_api_key` input that was used as an argument to our Dockerfile as a bash variable as shown below:

```bash
PACKAGE_CLOUD_API_KEY="$1"
```

We then run the `cmake` build command that varies based on the architecture of our operating system.

```bash
case "$DOMAIN_SIZE" in
  	"64bit")
		cmake -S . -B ./build -DSOUFFLE_DOMAIN_64BIT=ON
    ;;

  	"32bit")
		cmake -S . -B ./build
    ;;
esac
```

We then create our package by running the following command.

```bash
cmake --build ./build --parallel "$(nproc)" --target package
```

Note that the above command is functionally equivalent to running the `cpack` command within the `./build` directory. The reason we use the above variant is for performance reasons. 

When generating packages using the `cpack` command, it automatically rebuilds the entire project. This behaviour only affects users that use `Unix Makefiles` as their `CPACK_CMAKE_GENERATOR` and a deeper explanation about why this is the case can be found [here](https://stackoverflow.com/a/57530945/7489488). Unfortunately, since the `cpack` command does not accept any command line arguments that specify a parallel build level, building the Souffle project in single-threaded mode takes a very long time. Our alternative (specified above) allows the build phase to run on as many cores as possible using the `nproc` command.

Finally, we navigate to our `./build` directory and upload the newly created package to PackageCloud.

```bash
cd build

PACKAGECLOUD_TOKEN="$PACKAGE_CLOUD_API_KEY" package_cloud push souffle-lang/souffle-test/$PKG_CLOUD_OS_NAME "$(ls *$PKG_EXTENSION | head -n1)"
```

PackageCloud has a concept called "repos", which is simply a repository or directory of related packages. At this stage in time, all packages are uploaded to the `souffle-test` repo (as shown in the above command). This repo can be explored at [this link](https://packagecloud.io/souffle-lang/souffle-test). However, at a future date when we are ready to distribute packages via PackageCloud, the repo should be changed to `souffle`, which can be found [here](https://packagecloud.io/souffle-lang/souffle).

## Explanation of changes made to `CMakeLists.txt`

The changes we made to `CMakeLists.txt` to enable packaging are shown below:

```makefile
# --------------------------------------------------
# Utility function to help us distinguish between Linux distros when packaging
# --------------------------------------------------

function(get_linux_lsb_release_information)
    find_program(LSB_RELEASE_EXEC lsb_release)
    if(NOT LSB_RELEASE_EXEC)
        message(FATAL_ERROR "Could not detect lsb_release executable, can not gather required information")
    endif()

    execute_process(COMMAND "${LSB_RELEASE_EXEC}" --short --id OUTPUT_VARIABLE LSB_RELEASE_ID_SHORT OUTPUT_STRIP_TRAILING_WHITESPACE)
    execute_process(COMMAND "${LSB_RELEASE_EXEC}" --short --release OUTPUT_VARIABLE LSB_RELEASE_VERSION_SHORT OUTPUT_STRIP_TRAILING_WHITESPACE)
    execute_process(COMMAND "${LSB_RELEASE_EXEC}" --short --codename OUTPUT_VARIABLE LSB_RELEASE_CODENAME_SHORT OUTPUT_STRIP_TRAILING_WHITESPACE)

    set(LSB_RELEASE_ID_SHORT "${LSB_RELEASE_ID_SHORT}" PARENT_SCOPE)
    set(LSB_RELEASE_VERSION_SHORT "${LSB_RELEASE_VERSION_SHORT}" PARENT_SCOPE)
    set(LSB_RELEASE_CODENAME_SHORT "${LSB_RELEASE_CODENAME_SHORT}" PARENT_SCOPE)
endfunction()

# --------------------------------------------------
# CPack configuration
# --------------------------------------------------

SET(CPACK_PACKAGE_CONTACT "Patrick H.")
SET(CPACK_PACKAGE_DESCRIPTION "Souffle - A Datalog Compiler")
SET(CPACK_PACKAGE_DESCRIPTION_SUMMARY "A Datalog Compiler")

# Use all available threads (primarily for compression of files)
SET(CPACK_THREADS 0)

# Make sure changelog, bash-completion and other important files in debian directory also packaged
SET(CPACK_DEBIAN_PACKAGE_CONTROL_EXTRA "${CMAKE_SOURCE_DIR}/debian/changelog.in" "${CMAKE_SOURCE_DIR}/debian/souffle.bash-completion" "${CMAKE_SOURCE_DIR}/debian/copyright")

# --------------------------------------------------
# CPack configuration for Linux
# --------------------------------------------------
if (CMAKE_SYSTEM_NAME MATCHES "Linux")
	get_linux_lsb_release_information()
  if (LSB_RELEASE_ID_SHORT MATCHES "Ubuntu")
		# Generate just DEB
		SET(CPACK_GENERATOR "DEB")
		# --------------------------------------------------
		# Variables relevent to DEB packages
		# --------------------------------------------------

		# Specifying runtime dependencies
		set(CPACK_DEBIAN_PACKAGE_DEPENDS "g++ (>= 7), libffi-dev, libncurses5-dev, libsqlite3-dev, mcpp, zlib1g-dev")

		# Auto-generate any runtime dependencies that are required
		SET(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)

		# Architectures are actually auto-detected so no need to set this variable
		# SET(CPACK_DEBIAN_PACKAGE_ARCHITECTURE "i386")
	endif()

  if (LSB_RELEASE_ID_SHORT MATCHES "Fedora")
		# Generate both DEB and RPM packages
		SET(CPACK_GENERATOR "RPM")

		# --------------------------------------------------
		# Variables relevent to RPM packages
		# --------------------------------------------------

		# Specifying runtime dependencies
		set(CPACK_RPM_PACKAGE_REQUIRES "g++ >= 7, libffi, libffi-devel, ncurses-devel, libsqlite3x, mcpp, zlib-devel")

		# Don't auto-detect dependencies and provides
		SET(CPACK_RPM_PACKAGE_AUTOREQPROV "no")
	endif()
endif()

INCLUDE(CPack)
```

The following is a utility function that depends on the `lsb-release` package to be installed. Its purpose is to distinguish between the various flavours of Linux and save this information into variables that can be used later on. The main variable to be used is  `LSB_RELEASE_ID_SHORT`.

```makefile
function(get_linux_lsb_release_information)
    find_program(LSB_RELEASE_EXEC lsb_release)
    if(NOT LSB_RELEASE_EXEC)
        message(FATAL_ERROR "Could not detect lsb_release executable, can not gather required information")
    endif()

    execute_process(COMMAND "${LSB_RELEASE_EXEC}" --short --id OUTPUT_VARIABLE LSB_RELEASE_ID_SHORT OUTPUT_STRIP_TRAILING_WHITESPACE)
    execute_process(COMMAND "${LSB_RELEASE_EXEC}" --short --release OUTPUT_VARIABLE LSB_RELEASE_VERSION_SHORT OUTPUT_STRIP_TRAILING_WHITESPACE)
    execute_process(COMMAND "${LSB_RELEASE_EXEC}" --short --codename OUTPUT_VARIABLE LSB_RELEASE_CODENAME_SHORT OUTPUT_STRIP_TRAILING_WHITESPACE)

    set(LSB_RELEASE_ID_SHORT "${LSB_RELEASE_ID_SHORT}" PARENT_SCOPE)
    set(LSB_RELEASE_VERSION_SHORT "${LSB_RELEASE_VERSION_SHORT}" PARENT_SCOPE)
    set(LSB_RELEASE_CODENAME_SHORT "${LSB_RELEASE_CODENAME_SHORT}" PARENT_SCOPE)
endfunction()
```

We then set some basic configuration variables for our package as shown:

```makefile
SET(CPACK_PACKAGE_CONTACT "Patrick H.")
SET(CPACK_PACKAGE_DESCRIPTION "Souffle - A Datalog Compiler")
SET(CPACK_PACKAGE_DESCRIPTION_SUMMARY "A Datalog Compiler")
```

We then set the following variable in order to instruct `cpack` to use all available threads when performing parallelised operations such as compression of files.

```makefile
SET(CPACK_THREADS 0)
```

The following line ensures that we copy the `[changelog.in](http://changelog.in)` file, the `souffle.bash-completion` file and the `copyright` file into the final package. Note that copying the `souffle.bash-completion` file into the final package is not a requirement for bash completion to work (which will be explained in a later section).

```makefile
SET(CPACK_DEBIAN_PACKAGE_CONTROL_EXTRA "${CMAKE_SOURCE_DIR}/debian/changelog.in" "${CMAKE_SOURCE_DIR}/debian/souffle.bash-completion" "${CMAKE_SOURCE_DIR}/debian/copyright")
```

We then set configuration variables for packaging depending on the platform `cmake` is currently running on. For example, if the system is Linux-based, we first run our utility function via `get_linux_lsb_release_information()`. If the Linux operating system is Ubuntu, we set the generator to "DEB" since we want to generate Debian packages. We also specify Souffle's run-time dependencies via the `CPACK_DEBIAN_PACKAGE_DEPENDS` variable.

A similar process is repeated if the Linux operating system is Fedora. However, notice that the  dependencies for Fedora are named differently than Ubuntu. For example, the equivalent dependency for `libncurses5-dev` in Ubuntu is called `ncurses-devel` in Fedora. The process of discovering equivalent dependencies requires research and experimentation.

To package for other flavours of Linux, create a new `if` branch and repeat the demonstrated steps above.

```makefile
if (CMAKE_SYSTEM_NAME MATCHES "Linux")
	get_linux_lsb_release_information()
  if (LSB_RELEASE_ID_SHORT MATCHES "Ubuntu")
		SET(CPACK_GENERATOR "DEB")
		set(CPACK_DEBIAN_PACKAGE_DEPENDS "g++ (>= 7), libffi-dev, libncurses5-dev, libsqlite3-dev, mcpp, zlib1g-dev")
		SET(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
	endif()

  if (LSB_RELEASE_ID_SHORT MATCHES "Fedora")
		SET(CPACK_GENERATOR "RPM")
		set(CPACK_RPM_PACKAGE_REQUIRES "g++ >= 7, libffi, libffi-devel, ncurses-devel, libsqlite3x, mcpp, zlib-devel")
		SET(CPACK_RPM_PACKAGE_AUTOREQPROV "no")
	endif()
endif()
```

Finally, we add the following line so that `cmake` can generate packages.

```makefile
INCLUDE(CPack)
```

# Bash completion

Once the user installs the package, the relevant files to allow `bash-completion` to work are installed on the user's directory as specified by the following `cmake` instructions.

```makefile
find_package (bash-completion)
if (BASH_COMPLETION_FOUND)
    message(STATUS "Using bash completion dir ${BASH_COMPLETION_COMPLETIONSDIR}")
else()
    set (BASH_COMPLETION_COMPLETIONSDIR "/etc/bash_completion.d")
    message (STATUS "Using fallback bash completion dir ${BASH_COMPLETION_COMPLETIONSDIR}")
endif()

install(
    FILES "${CMAKE_SOURCE_DIR}/debian/souffle.bash-completion"
    DESTINATION ${BASH_COMPLETION_COMPLETIONSDIR}
    RENAME "souffle"
)
```

Note the above `install` command copies our `souffle.bash-completion` file to the relevant directory specified by the `bash-completion` package via the `BASH_COMPLETION_COMPLETIONSDIR` configuration variable. For Ubuntu, the `BASH_COMPLETION_COMPLETIONSDIR` variable corresponds to  `/usr/share/bash-completion/completions` directory, which is where bash-completion files are located. We also must rename our `souffle.bash-completion` file to `souffle` as this is requirement for the the `bash-completion` package as outlined in their documentation [here](https://github.com/scop/bash-completion#faq):

> The completion filename for command foo in this directory should be either `foo`, or `foo.bash`.