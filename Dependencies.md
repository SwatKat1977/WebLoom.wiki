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

## libMagic
File/libmagic utility, which can guess mime types and character sets.

- Required Environment Variable (Library): WEBLOOM_LIBMAGIC_INC, WEBLOOM_LIBMAGIC_LIB
- Required Environment Variable (Library): WEBLOOM_LIBMAGIC_LIB

### Building On Windows

- .\vcpkg install libmagic

The libMagic file is stored in a different place on Windows, so you must set WEBLOOM_LIBMAGIC_FILE. The location will be:

`{vcpkg path}\packages\libmagic_x64-windows\share\libmagic\misc\magic.mgc`

## Inja

Inja is a templating system.

- Required Environment Variable (Library): WEBLOOM_INJA_INC

### Building On Windows

vcpkg install inja

## Nlohmann

Nlohmann is a JSON format tool.

- Required Environment Variable (Library): WEBLOOM_NLOHMANN_INC

### Building On Windows

vcpkg install nlohmann-json
