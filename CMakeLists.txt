cmake_minimum_required(VERSION 3.16)

project(pardus-pen VERSION 0.0.0 LANGUAGES C CXX)

include(GNUInstallDirs)
include(FindPkgConfig)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

option(RESOURCES "Build Qt resources" ON)
option(SAVE "Enable libarchive save/load support" ON)
option(ETAP19 "Enable ETAP19 build flags" OFF)
option(SCREENSHOT "Enable screenshot support" ON)
option(PDF "Enable PDF support" ON)
option(DBUS "Enable DBus support" ON)
option(FIX1 "Disable template-id-cdtor as error" OFF)

set(QT_VERSION "6" CACHE STRING "Qt major version to use (5 or 6)")
set_property(CACHE QT_VERSION PROPERTY STRINGS 5 6)
set(BACKGROUNDS_DIR "/usr/share/pardus/pardus-pen/backgrounds" CACHE STRING "Background image install directory")
set(ICON_NAME "pardus-pen" CACHE STRING "Installed application icon name")

if(QT_VERSION STREQUAL "5")
    find_package(Qt5 REQUIRED COMPONENTS Core Gui Widgets Svg)
elseif(QT_VERSION STREQUAL "6")
    find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets Svg)
else()
    message(FATAL_ERROR "Your Qt version is not supported")
endif()

set(SOURCES
    src/main.cpp
    src/widgets/DrawingWidget.cpp
    src/utils/Selection.cpp
    src/utils/Geometry.cpp
    src/SetupWidgets.cpp
    src/utils/Settings.cpp
    src/widgets/OverView.cpp
    src/widgets/FloatingWidget.cpp
    src/widgets/FloatingSettings.cpp
    src/widgets/WhiteBoard.cpp
    src/widgets/Background.cpp
    src/widgets/ScreenshotWidget.cpp
    src/widgets/Button.cpp
    src/tools/update.cpp
    src/tools/icon.cpp
    src/tools/background.cpp
    src/tools/mainWindow.cpp
    src/tools/screenshot.cpp
    src/tools/save-load.cpp
    src/tools/pen.cpp
    src/utils/misc.c
    src/utils/eta-keyboard.cpp
)

if(RESOURCES)
    execute_process(
        COMMAND /bin/sh ${CMAKE_CURRENT_SOURCE_DIR}/data/genresource.sh
        WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
        COMMAND_ERROR_IS_FATAL ANY
    )

    if(NOT ETAP19)
        set(RCC_OPTIONS OPTIONS -threshold 0 --compress 9 --compress-algo zlib)
    endif()

    qt_add_resources(SOURCES data/resources.qrc ${RCC_OPTIONS})
endif()

add_executable(pardus-pen ${SOURCES})

target_compile_options(pardus-pen PRIVATE
    -Wextra
    -Wall
    -Werror
    -g3
    -Wno-error=deprecated-declarations
    -fPIC
    -fpermissive
)

target_compile_options(pardus-pen PRIVATE
    $<$<COMPILE_LANGUAGE:C>:-Wno-error=calloc-transposed-args>
)

if(FIX1)
    target_compile_options(pardus-pen PRIVATE -Wno-error=template-id-cdtor)
endif()

target_include_directories(pardus-pen PRIVATE src/tools)
target_compile_definitions(pardus-pen PRIVATE BGDIR="${BACKGROUNDS_DIR}")

# Tell main.cpp where the compiled .mo files will live after install. We use
# the actual configured install prefix instead of hard-coding /usr/share so
# that running `cmake --install` to the default /usr/local prefix still
# yields a working translation lookup. At runtime the user can still
# override this with the PARDUS_PEN_LOCALE_DIR environment variable.
target_compile_definitions(pardus-pen PRIVATE
    LOCALE_DIR="${CMAKE_INSTALL_FULL_LOCALEDIR}")

if(SCREENSHOT)
    target_compile_definitions(pardus-pen PRIVATE screenshot)
    target_sources(pardus-pen PRIVATE src/utils/ScreenShot.cpp)
endif()

if(ETAP19)
    target_compile_definitions(pardus-pen PRIVATE ETAP19)
    find_package(Threads REQUIRED)
    target_link_libraries(pardus-pen PRIVATE Threads::Threads)
endif()

if(DBUS)
    pkg_check_modules(DBUS1 REQUIRED IMPORTED_TARGET dbus-1)
    target_compile_definitions(pardus-pen PRIVATE DBUS)
    target_link_libraries(pardus-pen PRIVATE PkgConfig::DBUS1)

    if(SCREENSHOT)
        target_sources(pardus-pen PRIVATE src/utils/ScreenShotXdg.c)
    endif()
endif()

if(SAVE)
    pkg_check_modules(LIBARCHIVE REQUIRED IMPORTED_TARGET libarchive)
    target_compile_definitions(pardus-pen PRIVATE LIBARCHIVE)
    target_sources(pardus-pen PRIVATE src/utils/Archive.cpp)
    target_link_libraries(pardus-pen PRIVATE PkgConfig::LIBARCHIVE)
endif()

if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_definitions(pardus-pen PRIVATE DEBUG)
endif()

if(PDF)
    target_sources(pardus-pen PRIVATE src/utils/pdf.cpp)
endif()

if(QT_VERSION STREQUAL "5")
    target_compile_definitions(pardus-pen PRIVATE QT5)
    target_link_libraries(pardus-pen PRIVATE Qt5::Core Qt5::Gui Qt5::Widgets Qt5::Svg)

    if(DBUS)
        find_package(Qt5 REQUIRED COMPONENTS DBus)
        target_link_libraries(pardus-pen PRIVATE Qt5::DBus)
    endif()

    if(PDF)
        find_package(Qt5 REQUIRED COMPONENTS PrintSupport)
        pkg_check_modules(POPPLER_QT REQUIRED IMPORTED_TARGET poppler-qt5)
        target_compile_definitions(pardus-pen PRIVATE QPRINTER)
        target_link_libraries(pardus-pen PRIVATE Qt5::PrintSupport PkgConfig::POPPLER_QT)
    endif()
elseif(QT_VERSION STREQUAL "6")
    target_compile_definitions(pardus-pen PRIVATE QT6)
    target_link_libraries(pardus-pen PRIVATE Qt6::Core Qt6::Gui Qt6::Widgets Qt6::Svg)

    if(DBUS)
        find_package(Qt6 REQUIRED COMPONENTS DBus)
        target_link_libraries(pardus-pen PRIVATE Qt6::DBus)
    endif()

    if(PDF)
        find_package(Qt6 REQUIRED COMPONENTS PrintSupport)
        pkg_check_modules(POPPLER_QT REQUIRED IMPORTED_TARGET poppler-qt6)
        target_compile_definitions(pardus-pen PRIVATE QPRINTER)
        target_link_libraries(pardus-pen PRIVATE Qt6::PrintSupport PkgConfig::POPPLER_QT)
    endif()
else()
    message(FATAL_ERROR "Your Qt version is not supported")
endif()

install(TARGETS pardus-pen RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

# --- Translations (gettext .po -> .mo) ----------------------------------
# Compile every .po file under po/ to a binary .mo at build time and install
# it to ${prefix}/share/locale/<lang>/LC_MESSAGES/pardus-pen.mo so the
# runtime gettext() lookups in src/main.cpp can find them.
find_program(MSGFMT_EXECUTABLE msgfmt)
if(MSGFMT_EXECUTABLE)
    set(GETTEXT_DOMAIN "pardus-pen")
    file(GLOB PO_FILES CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/po/*.po)
    set(MO_FILES "")
    foreach(PO_FILE ${PO_FILES})
        get_filename_component(LANG ${PO_FILE} NAME_WE)
        set(MO_DIR ${CMAKE_CURRENT_BINARY_DIR}/po/${LANG}/LC_MESSAGES)
        set(MO_FILE ${MO_DIR}/${GETTEXT_DOMAIN}.mo)
        add_custom_command(
            OUTPUT ${MO_FILE}
            COMMAND ${CMAKE_COMMAND} -E make_directory ${MO_DIR}
            COMMAND ${MSGFMT_EXECUTABLE} --output-file=${MO_FILE} ${PO_FILE}
            DEPENDS ${PO_FILE}
            COMMENT "Compiling translation ${LANG}.po"
            VERBATIM
        )
        list(APPEND MO_FILES ${MO_FILE})
        install(FILES ${MO_FILE}
                DESTINATION ${CMAKE_INSTALL_LOCALEDIR}/${LANG}/LC_MESSAGES)
    endforeach()
    add_custom_target(translations ALL DEPENDS ${MO_FILES})
else()
    message(WARNING "msgfmt not found; translations will not be built")
endif()
# ------------------------------------------------------------------------

file(GLOB BACKGROUND_FILES CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/data/backgrounds/*)
install(FILES ${BACKGROUND_FILES} DESTINATION ${BACKGROUNDS_DIR})

set(ICON_INSTALL_DIR ${CMAKE_INSTALL_DATAROOTDIR}/icons/hicolor/scalable/apps)
install(FILES data/tr.org.pardus.pen.svg DESTINATION ${ICON_INSTALL_DIR} RENAME ${ICON_NAME}.svg)
install(FILES data/tr.org.pardus.pen.mime.xml DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/mime/packages)

string(TIMESTAMP RELEASE_DATE "%Y-%m-%d")
set(VERSION ${PROJECT_VERSION})
set(DATE ${RELEASE_DATE})
configure_file(data/tr.org.pardus.pen.appdata.xml.in tr.org.pardus.pen.appdata.xml @ONLY)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/tr.org.pardus.pen.appdata.xml DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/metainfo)

set(ICON ${ICON_NAME})
configure_file(data/tr.org.pardus.pen.desktop.in tr.org.pardus.pen.desktop @ONLY)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/tr.org.pardus.pen.desktop DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/applications)
