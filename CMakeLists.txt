cmake_minimum_required(VERSION 3.14)
project(OpenRGBMchoseG75Plugin VERSION 1.0.4 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui Widgets)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui Widgets)

if(UNIX AND NOT APPLE)
    find_package(PkgConfig QUIET)
    if(PKG_CONFIG_FOUND)
        pkg_check_modules(HIDAPI hidapi-hidraw)
    endif()
endif()

set(COMMON_INCLUDES
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb
    ${CMAKE_CURRENT_SOURCE_DIR}/plugin
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/RGBController
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/Detectors
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/dependencies/hidapi/hidapi
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/dependencies/hidapi-win/include
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/dependencies/json
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/dependencies/hue-plusplus/include
)

if(UNIX AND NOT APPLE)
    if(HIDAPI_FOUND AND HIDAPI_INCLUDE_DIRS)
        list(APPEND COMMON_INCLUDES ${HIDAPI_INCLUDE_DIRS})
    else()
        list(APPEND COMMON_INCLUDES /usr/include/hidapi)
    endif()
endif()

# Upstream OpenRGB sources (compiled once)
add_library(OpenRGBUpstreamObjects OBJECT
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/RGBController/RGBController.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/StringUtils.cpp
)
target_include_directories(OpenRGBUpstreamObjects PRIVATE ${COMMON_INCLUDES})

# Shared MCHOSE G75 driver & plugin common sources (compiled once)
add_library(MchoseG75CommonObjects OBJECT
    plugin/LogManagerStub.cpp
    plugin/MchoseG75PluginCommon.cpp
    openrgb/MchoseG75Controller.cpp
    openrgb/RGBController_MchoseG75.cpp
)
target_include_directories(MchoseG75CommonObjects PRIVATE ${COMMON_INCLUDES})
target_link_libraries(MchoseG75CommonObjects PRIVATE
    Qt${QT_VERSION_MAJOR}::Core
    Qt${QT_VERSION_MAJOR}::Gui
    Qt${QT_VERSION_MAJOR}::Widgets
)
target_compile_definitions(MchoseG75CommonObjects PRIVATE
    MCHOSE_G75_PLUGIN_VERSION="${PROJECT_VERSION}"
)

# 1. Wired Plugin (USB Type-C)
add_library(OpenRGBMchoseG75WiredPlugin SHARED
    plugin/MchoseG75WiredPlugin.h
    plugin/MchoseG75WiredPlugin.cpp
    $<TARGET_OBJECTS:OpenRGBUpstreamObjects>
    $<TARGET_OBJECTS:MchoseG75CommonObjects>
)

# 2. Wireless Plugin (2.4G USB Dongle)
add_library(OpenRGBMchoseG75WirelessPlugin SHARED
    plugin/MchoseG75WirelessPlugin.h
    plugin/MchoseG75WirelessPlugin.cpp
    $<TARGET_OBJECTS:OpenRGBUpstreamObjects>
    $<TARGET_OBJECTS:MchoseG75CommonObjects>
)

set(PLUGIN_TARGETS OpenRGBMchoseG75WiredPlugin OpenRGBMchoseG75WirelessPlugin)

foreach(tgt ${PLUGIN_TARGETS})
    target_include_directories(${tgt} PRIVATE ${COMMON_INCLUDES})
    target_compile_definitions(${tgt} PRIVATE
        MCHOSE_G75_PLUGIN_VERSION="${PROJECT_VERSION}"
    )
    target_link_libraries(${tgt} PRIVATE
        Qt${QT_VERSION_MAJOR}::Core
        Qt${QT_VERSION_MAJOR}::Gui
        Qt${QT_VERSION_MAJOR}::Widgets
    )
    set_target_properties(${tgt} PROPERTIES PREFIX "")

    if(WIN32)
        target_link_libraries(${tgt} PRIVATE
            ${CMAKE_CURRENT_SOURCE_DIR}/openrgb_src/dependencies/hidapi-win/x64/hidapi.lib
        )
    elseif(UNIX AND NOT APPLE)
        if(HIDAPI_FOUND)
            target_link_libraries(${tgt} PRIVATE ${HIDAPI_LIBRARIES})
        else()
            target_link_libraries(${tgt} PRIVATE hidapi-hidraw)
        endif()
    endif()
endforeach()

# Enable strict warnings on project-owned targets
foreach(tgt MchoseG75CommonObjects OpenRGBMchoseG75WiredPlugin OpenRGBMchoseG75WirelessPlugin)
    if(MSVC)
        target_compile_options(${tgt} PRIVATE /W4)
    else()
        target_compile_options(${tgt} PRIVATE -Wall -Wextra)
    endif()
endforeach()
