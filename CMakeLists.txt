cmake_minimum_required(VERSION 3.16)

project(Galatic_Inc_Alpha)
set(CMAKE_CXX_STANDARD 20)

# Windows-specific settings
if(WIN32)
    if (POLICY CMP0141)
        cmake_policy(SET CMP0141 NEW)
        set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
    endif()

    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

# SFML setup - manual configuration
if(WIN32)
    # Windows: use the bundled static SFML in dependencies/SFML
    set(SFML_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/dependencies/SFML")
    include_directories(${SFML_ROOT}/include)
    link_directories(${SFML_ROOT}/lib)
    add_definitions(-DSFML_STATIC)
else()
    # Linux/macOS: this game uses the SFML 2.6 API, but newer distros ship
    # SFML 3 (not compatible), so download and build SFML 2.6.2 ourselves.
    include(FetchContent)
    set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
    set(SFML_BUILD_NETWORK OFF CACHE BOOL "" FORCE)
    set(SFML_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
    set(SFML_BUILD_DOC OFF CACHE BOOL "" FORCE)
    FetchContent_Declare(SFML
        GIT_REPOSITORY https://github.com/SFML/SFML.git
        GIT_TAG 2.6.2
        GIT_SHALLOW ON
    )
    FetchContent_MakeAvailable(SFML)
endif()

# Add ImGui subdirectory
add_subdirectory(dependencies/imgui)

# Source files
file(GLOB_RECURSE MY_SOURCES CMAKE_CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp")

add_executable(Galatic_Inc_Alpha ${MY_SOURCES})

target_include_directories(Galatic_Inc_Alpha PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include/")

target_compile_definitions(Galatic_Inc_Alpha PUBLIC RESOURCES_PATH="${CMAKE_CURRENT_SOURCE_DIR}/")

# Platform-specific linking
if(WIN32)
    target_link_libraries(Galatic_Inc_Alpha
        PRIVATE
        # SFML Release libraries
        $<$<CONFIG:Release>:sfml-graphics-s>
        $<$<CONFIG:Release>:sfml-window-s>
        $<$<CONFIG:Release>:sfml-system-s>
        $<$<CONFIG:Release>:sfml-audio-s>
        
        # SFML Debug libraries  
        $<$<CONFIG:Debug>:sfml-graphics-s-d>
        $<$<CONFIG:Debug>:sfml-window-s-d>
        $<$<CONFIG:Debug>:sfml-system-s-d>
        $<$<CONFIG:Debug>:sfml-audio-s-d>
        
        # ImGui
        imgui
        
        # SFML static dependencies
        opengl32
        winmm
        gdi32
        freetype
        openal32
        flac
        vorbisenc
        vorbisfile
        vorbis
        ogg
    )
else()
    # Linux linking
    target_link_libraries(Galatic_Inc_Alpha
        PRIVATE
        sfml-graphics
        sfml-window
        sfml-system
        sfml-audio
        imgui
        GL
        pthread
    )
endif()

set_property(TARGET Galatic_Inc_Alpha PROPERTY CXX_STANDARD 20)