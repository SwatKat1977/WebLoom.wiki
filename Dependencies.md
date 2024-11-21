# Build Dependencies

The following dependencies are required to build the WebLoom framework.

## Installing Visual Code Package Manager (Windows)

To install the Visual Code Package Manager on Windows to make dependency manager easy you will need to:

- git clone https://github.com/microsoft/vcpkg.git
- cd vcpkg
- .\bootstrap-vcpkg.bat

## SPD
SPD is a Fast C++ logging library

GitHub Repository: https://github.com/gabime/spdlog

Required Environment Variable: WEBLOOM_SDP_INC

### Installing on Linux (Debian)

sudo apt install libspdlog-dev

## libMagic
File/libmagic utility, which can guess mime types and character sets.

- Required Environment Variable (Includes): WEBLOOM_LIBMAGIC_INC
- Required Environment Variable (Library): WEBLOOM_LIBMAGIC_LIB

### Building On Windows

- .\vcpkg install libmagic

The libMagic file is stored in a different place on Windows, so you must set WEBLOOM_LIBMAGIC_FILE. The location will be:

`{vcpkg path}\packages\libmagic_x64-windows\share\libmagic\misc\magic.mgc`

## Nlohmann

Nlohmann is a JSON format tool.

- Required Environment Variable (Includes): WEBLOOM_NLOHMANN_INC

### Installing On Windows

vcpkg install nlohmann-json

### Installing on Linux (Debian)

* Get JSON header - `wget https://github.com/nlohmann/json/releases/download/v3.11.2/json.hpp -O json.hpp`
* Copy to it's final location

## Inja

Inja is a templating system.

- Required Environment Variable (Includes): WEBLOOM_INJA_INC

### Installing On Windows

vcpkg install inja

## Google Test / Google Mock (Unit tests only)

- Required Environment Variable (Includes): WEBLOOM_GMOCK_INC

### Installing On Windows

vcpkg install gtest
