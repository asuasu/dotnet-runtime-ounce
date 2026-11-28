set(SOURCES
    dn-u16.cpp
    ${CLR_SRC_NATIVE_DIR}/minipal/time.c
)

if(CLR_CMAKE_TARGET_SWITCH2)
    list(APPEND SOURCES ${SWITCH2_COMPAT_DIR}/coreclr_doublemapping.cpp)
else()
    list(APPEND SOURCES doublemapping.cpp)
endif()

if(NOT CLR_CROSS_COMPONENTS_BUILD)
    list(APPEND SOURCES
        ${CLR_SRC_NATIVE_DIR}/minipal/cpufeatures.c
    )
endif()

add_library(coreclrminipal
    STATIC
    ${SOURCES}
)

include(${CLR_SRC_NATIVE_DIR}/minipal/configure.cmake)
include_directories(${CMAKE_CURRENT_BINARY_DIR})
