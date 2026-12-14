# Template version: 1.0.0
# Sets the version of CMakeLists.txt file.
# Never, under any circumstances, change this line. It is used by
# the module generation script to identify the template version.

#======================== Library configuration ===============================#
# Publicly included directories to provide headers include
set( StartUp_PublicIncludeDirs
    
)


# Privately included directories to provide headers include
set( StartUp_PrivateIncludeDirs
    ${CMAKE_CURRENT_SOURCE_DIR}
)


# Source files list for current library generation
set( StartUp_SourceFiles
    StartUp.c
)


# List of public header files provided by the current library
set( StartUp_PublicHeaders 
    StartUp_Types.h
    StartUp_Port.h
)


# List of dependent libraries that are publicly used by the current library
set( StartUp_PublicDependentLibs
    Ral_Lib
)


# List of dependent libraries that are privately used by the current library
set( StartUp_PrivateDependentLibs
    Nvic_Lib
    Rcc_Lib
    BspMain_Lib
)

# Multi-core project - the first core of TARGET_CORES initializes the system, the other cores wait for it (CoreSync)
set(StartUp_CoreRole "")
list(LENGTH TARGET_CORES STARTUP_CORES_COUNT)
if(STARTUP_CORES_COUNT GREATER 1)
    list(APPEND StartUp_PrivateDependentLibs CoreSync_Lib)
    list(GET TARGET_CORES 0 STARTUP_SYSTEM_CORE)
    if(TARGET_CORE STREQUAL STARTUP_SYSTEM_CORE)
        set(StartUp_CoreRole STARTUP_CORE_SYSTEM)
    else()
        set(StartUp_CoreRole STARTUP_CORE_WAITING)
    endif()
endif()


#========================== Library generation ================================#
# Create library
add_library(StartUp_Lib STATIC ${StartUp_SourceFiles})


# Include necessary libraries to the target
target_link_libraries( StartUp_Lib
    PUBLIC 
        ${StartUp_PublicDependentLibs} 
    PRIVATE 
        ${StartUp_PrivateDependentLibs}
)


# Role of the core in a multi-core project (empty in a single-core project)
target_compile_definitions(StartUp_Lib PRIVATE ${StartUp_CoreRole})


# Set public headers directory path in build folder
set(PUBLIC_HEADERS_DIR ${CMAKE_CURRENT_BINARY_DIR}/PublicHeaders)

# Generates the public headers directory in build folder
file(MAKE_DIRECTORY ${PUBLIC_HEADERS_DIR})

# Process all public headers
foreach(PublicHeader IN LISTS StartUp_PublicHeaders)
    
    # Copy (or configure) only the public header there
    configure_file(
        ${CMAKE_CURRENT_SOURCE_DIR}/${PublicHeader} 
        ${PUBLIC_HEADERS_DIR}/${PublicHeader}
        COPYONLY
    )
    
endforeach()


# Set include directories for the created target
target_include_directories( StartUp_Lib
    PUBLIC
        $<BUILD_INTERFACE:${PUBLIC_HEADERS_DIR}>
        $<INSTALL_INTERFACE:include>
        ${StartUp_PublicIncludeDirs}
    PRIVATE
        ${StartUp_PrivateIncludeDirs}
)


# Print status message
message(STATUS "StartUp_Lib library created")

#========================= Documentation configuration ========================#
if(DOXYGEN_AVAILABLE STREQUAL "ON")
    Doxygen_AddPath("${CMAKE_CURRENT_SOURCE_DIR}/")
endif()
