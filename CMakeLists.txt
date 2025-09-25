cmake_minimum_required(VERSION 3.14)
project(lekhika-trainer LANGUAGES CXX)

find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets Network)
find_package(ICU REQUIRED COMPONENTS uc i18n)
find_package(SQLite3)
find_package(liblekhika)

add_executable(lekhika-trainer
    src/lekhika-trainer.cpp
)

target_include_directories(lekhika-trainer PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
)

target_link_libraries(lekhika-trainer PRIVATE
    Qt6::Core
    Qt6::Widgets
    Qt6::Network
    ICU::uc
    liblekhika::liblekhika
)

if(SQLite3_FOUND)
    target_compile_definitions(lekhika-trainer PRIVATE HAVE_SQLITE3)
    target_link_libraries(lekhika-trainer PRIVATE SQLite::SQLite3)
endif()

install(TARGETS lekhika-trainer
    DESTINATION "${CMAKE_INSTALL_BINDIR}"
    COMPONENT Trainer
)

install(FILES lekhika-trainer.desktop
    DESTINATION "${CMAKE_INSTALL_DATAROOTDIR}/applications"
    COMPONENT Trainer
)

install(FILES lekhika-trainer.metainfo.xml
    DESTINATION "${CMAKE_INSTALL_DATAROOTDIR}/metainfo"
    COMPONENT Trainer
)

add_subdirectory(icons)
install(CODE "message(STATUS \"Installing icons...\")")

configure_file(
    "${CMAKE_SOURCE_DIR}/cmake_uninstall.cmake.in"
    "${CMAKE_BINARY_DIR}/cmake_uninstall.cmake"
    IMMEDIATE @ONLY
)

add_custom_target(uninstall
    COMMAND ${CMAKE_COMMAND} -P "${CMAKE_BINARY_DIR}/cmake_uninstall.cmake"
)
