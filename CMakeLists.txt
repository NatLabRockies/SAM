#####################################################################################################################
#
# CMake and System Settings
#
#####################################################################################################################

cmake_minimum_required(VERSION 3.24)

set(CMAKE_OSX_DEPLOYMENT_TARGET "12" CACHE STRING "Minimum OS X deployment version")

set(CMAKE_XCODE_ATTRIBUTE_OTHER_CODE_SIGN_FLAGS "-o linker-signed")

set(CMAKE_CXX_STANDARD 20)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF) 


#####################################################################################################################
#
# Project Settings
#
#####################################################################################################################

option(SAMAPI_EXPORT "Export of ssc binaries to the SAM_api directory; for Unix, compile ssc libraries for SAM_api" ON)

option(SAM_SKIP_AUTOGEN "Skips the automatic regeneration of SAMAPI files from export_config" ON)

Project(samos LANGUAGES CXX C)

if (SAMAPI_EXPORT)
	add_subdirectory(api)
endif()

include_directories(src $ENV{WEXDIR}/include $ENV{LKDIR}/include $ENV{SSCDIR} $ENV{RAPIDJSONDIR} $ENV{ORTOOLSDIR}/include ../tcs )

set(SAM_SRC src/private.h
    src/main_add.h
	src/ide.cpp            src/ide.h
	src/lossdiag.cpp       src/lossdiag.h
	src/defmgr.cpp         src/defmgr.h
	src/urdb.cpp           src/urdb.h
	src/macro.cpp          src/macro.h
	src/s3engine.cpp       src/s3engine.h
	src/s3objects.cpp      src/s3objects.h
	src/s3tool.cpp         src/s3tool.h
	src/s3view.cpp         src/s3view.h
	src/stochastic.cpp     src/stochastic.h
	src/urdb.cpp           src/urdb.h
	src/nohrsc.cpp	       src/nohrsc.h
	src/nsrdb.cpp          src/nsrdb.h
	src/windtoolkit.cpp    src/windtoolkit.h
	src/wavetoolkit.cpp    src/wavetoolkit.h
	src/gridsupport.cpp    src/gridsupport.h
	src/macro.cpp          src/macro.h
	src/p50p90.cpp         src/p50p90.h
	src/pvuncertainty.cpp  src/pvuncertainty.h
	src/reports.cpp        src/reports.h
	src/script.cpp         src/script.h
	src/graph.cpp          src/graph.h
	src/uncertainties.cpp  src/uncertainties.h
	src/excelexch.cpp      src/excelexch.h
	src/simulation.cpp     src/simulation.h
	src/library.cpp        src/library.h
	src/results.cpp        src/results.h
	src/ipagelist.cpp      src/ipagelist.h
	src/casewin.cpp        src/casewin.h
	src/invoke.cpp         src/invoke.h
	src/case.cpp           src/case.h
	src/main.cpp           src/main.h
	src/equations.cpp      src/equations.h
	src/inputpage.cpp      src/inputpage.h
	src/uiobjects.cpp      src/uiobjects.h
	src/lossadj.cpp        src/lossadj.h
	src/widgets.cpp        src/widgets.h
	src/variables.cpp      src/variables.h
	src/project.cpp        src/project.h
	src/object.cpp         src/object.h
	src/variablegrid.cpp   src/variablegrid.h
	src/parametric.cpp     src/parametric.h
	src/welcome.cpp        src/welcome.h
	src/ptlayoutctrl.cpp   src/ptlayoutctrl.h
	src/troughloop.cpp     src/troughloop.h
	src/shadingfactors.cpp src/shadingfactors.h
	src/materials.cpp      src/materials.h
	src/codegenerator.cpp  src/codegenerator.h
	src/combinecases.cpp src/combinecases.h
    src/ptesdesignptdialog.cpp src/ptesdesignptdialog.h
    src/geotools.cpp       src/geotools.h)


#####################################################################################################################
#
# Compile Options per Platform
#
#####################################################################################################################


set(CMAKE_POSITION_INDEPENDENT_CODE ON)

if(MSVC)
	add_compile_options(/W4 /MP)
	foreach (flag_var CMAKE_C_FLAGS_DEBUG CMAKE_CXX_FLAGS_DEBUG)
		set(${flag_var} "${${flag_var}} /D_DEBUG" CACHE STRING "compile flags" FORCE)
	endforeach()
	add_compile_definitions( _CRT_SECURE_NO_WARNINGS _MBCS __WXMSW__ __64BIT__)
	foreach (flag_var CMAKE_C_FLAGS_DEBUG CMAKE_CXX_FLAGS_DEBUG)
		set(${flag_var} "${${flag_var}} /D_DEBUG" CACHE STRING "compile flags" FORCE)
	endforeach()
else(MSVC)
	if (APPLE)
		add_definitions(-DWX_PRECOMP)
	else()
		add_compile_options(-Wno-deprecated)
	endif()
	add_compile_options(-Wall -Wno-unknown-pragmas -Wno-overloaded-virtual)
	if(CMAKE_BUILD_TYPE STREQUAL "Debug")
		add_compile_definitions(_DEBUG)
	else()
		add_compile_options(-O3 -DNDEBUG)
	endif()
endif(MSVC)
add_compile_options(${wxWidgets_CXX_FLAGS})
add_definitions(-DLK_USE_WXWIDGETS )



#####################################################################################################################
#
# Packages
#
#####################################################################################################################

if (UNIX)
    if (EXISTS /usr/local/bin/wx-config-3)
        set(wxWidgets_CONFIG_EXECUTABLE /usr/local/bin/wx-config-3)
    else ()
        set(wxWidgets_CONFIG_EXECUTABLE $ENV{WXMSW3}/bin/wx-config)
    endif ()

    if (APPLE)
        find_package(wxWidgets  QUIET REQUIRED xrc webview stc richtext ribbon propgrid aui gl html qa adv core xml net base )
    else()
	    find_package(wxWidgets QUIET  REQUIRED xrc stc richtext ribbon propgrid aui gl html qa adv core xml net base )
    endif()
else()
#    set(wxWidgets_ROOT_DIR $ENV{WXMSW3})
#    find_package(wxWidgets QUIET REQUIRED xrc stc richtext ribbon propgrid aui gl html qa adv core xml net base scintilla)
    set(CMAKE_CONFIGURATION_TYPES "Debug;Release" CACHE STRING "Debug and Release Builds Configured" FORCE)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /std:c++20")
    # for linking to Release build of ortools 
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreadedDLL")
    # Get the current debug flags and remove the /D_DEBUG option.
    string(REPLACE "/D_DEBUG" "" CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG}")
    # following does not force release libraries for wxWidgets using find_package
    #set(CMAKE_MAP_IMPORTED_CONFIG_DEBUG RELEASE)

    set(wxWidgets_ROOT_DIR $ENV{WXMSW3})
    find_package(wxWidgets QUIET  REQUIRED xrc webview stc richtext ribbon propgrid aui gl html qa adv core xml net base scintilla)

    # message("All wxWidgets: " ${wxWidgets_LIBRARIES})
    set(FOUND "false")
    foreach(lib ${wxWidgets_LIBRARIES})
        string(FIND ${lib} "optimized" INDEX)
        string(FIND ${lib} "debug" INDEX2)
        string(FIND ${lib} "wxWidgets" INDEX3)
        if (INDEX GREATER_EQUAL 0) # skip once
            set(FOUND "true")
            continue()
        elseif((INDEX2 LESS 0) AND (INDEX3 LESS 0))
            set(FOUND "true")
        endif()
        if (${FOUND} STREQUAL "true")
            set(FOUND "false")
            message("lib: ${lib}")
            list(APPEND WX_LIBS_LIST ${lib})
        endif()
    endforeach()

    list(JOIN WX_LIBS_LIST ";" wxWidgets_LIBRARIES)
    # message("Link Libraries for wxWidgets: ${wxWidgets_LIBRARIES}")
endif()

if (wxWidgets_FOUND)
    include(${wxWidgets_USE_FILE})
endif ()
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${wxWidgets_CXX_FLAGS}")


#####################################################################################################################
#
# CMake Targets
#
#####################################################################################################################

# Setup Application
if (APPLE)
	set(MACOSX_BUNDLE_ICON_FILE SAM.icns)
	set(SAM_ICON ${CMAKE_CURRENT_SOURCE_DIR}/build_resources/SAM.icns)
	set_source_files_properties(${SAM_ICON} PROPERTIES
		MACOSX_PACKAGE_LOCATION "Resources")
elseif(WIN32)
	set(SAM_ICON ${CMAKE_CURRENT_SOURCE_DIR}/build_resources/SAM.rc)
endif()

# have to make executables with different names so the .app's have different names
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
	add_executable(SAMOSd
			WIN32
			MACOSX_BUNDLE
			${SAM_SRC}
			${SAM_ICON})
	set(SAM_EXE SAMOSd)
else() # if Release or if MSVC multigenerator
	add_executable(SAMOS
			WIN32
			MACOSX_BUNDLE
			${SAM_SRC}
			${SAM_ICON})
	set(SAM_EXE SAMOS)
endif()
target_compile_features(${SAM_EXE} PUBLIC cxx_std_11)

if (MSVC)
	set_target_properties(${SAM_EXE}
		PROPERTIES
		LINK_FLAGS /SUBSYSTEM:WINDOWS
        DEBUG_POSTFIX "d"
		RUNTIME_OUTPUT_DIRECTORY $<1:${CMAKE_CURRENT_SOURCE_DIR}>/deploy/x64)
else()
    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
        set(SAM_NAME SAMOSd)
    else()
        set(SAM_NAME SAMOS)
    endif()
    if(APPLE)
        if (CMAKE_GENERATOR STREQUAL Xcode)
            if(CMAKE_BUILD_TYPE STREQUAL "Debug")
                set(SAM_APP ${CMAKE_CURRENT_BINARY_DIR}/Debug/${SAM_NAME}.app)
            else()
                set(SAM_APP ${CMAKE_CURRENT_BINARY_DIR}/Release/${SAM_NAME}.app)
            endif()
        else()
            set(SAM_APP ${CMAKE_CURRENT_BINARY_DIR}/${SAM_NAME}.app)
        endif()
    else()
        set(SAM_APP ${CMAKE_CURRENT_BINARY_DIR}/deploy)
        set_target_properties(${SAM_EXE}
                PROPERTIES
                OUTPUT_NAME ${SAM_NAME}.bin
                RUNTIME_OUTPUT_DIRECTORY ${SAM_APP}/linux_64)
    endif()
endif()

#####################################################################################################################
#
# Link Libraries and Options
#
#####################################################################################################################

if (${CMAKE_PROJECT_NAME} STREQUAL system_advisor_model)
	target_link_libraries(${SAM_EXE} lk wex ssc)
else()
	if (CMAKE_BUILD_TYPE STREQUAL "Release" OR "Release" IN_LIST CMAKE_CONFIGURATION_TYPES)
	    unset(WEX_LIB CACHE)
	    unset(LK_LIB CACHE)
	    unset(SSC_LIB CACHE)
	    find_library( WEX_LIB
			    NAMES wex.a wex.lib
			    PATHS $ENV{WEX_LIB} $ENV{WEXDIR}/build $ENV{WEXDIR}/build/Release)
	    find_library( LK_LIB
			    NAMES lk.a lk.lib
			    PATHS $ENV{LK_LIB} $ENV{LKDIR}/build $ENV{LKDIR}/build/Release)
	    find_library( SSC_LIB
			    NAMES ssc.dylib ssc.lib ssc.so
			    PATHS $ENV{SSC_LIB} $ENV{SSCDIR}/build/ssc $ENV{SSCDIR}/build/ssc/Release)
	    target_link_libraries(${SAM_EXE} optimized ${WEX_LIB} optimized ${SSC_LIB} optimized ${LK_LIB})
    endif()

	if (CMAKE_BUILD_TYPE STREQUAL "Debug" OR "Debug" IN_LIST CMAKE_CONFIGURATION_TYPES)
		unset(LKD_LIB CACHE)
		unset(WEXD_LIB CACHE)
		unset(SSCD_LIB CACHE)
		find_library( WEXD_LIB
				NAMES wexd.a wexd.lib
				PATHS $ENV{WEXD_LIB} $ENV{WEXDIR}/build $ENV{WEXDIR}/build/Debug)
		find_library( LKD_LIB
				NAMES lkd.a lkd.lib
				PATHS $ENV{LKD_LIB} $ENV{LKDIR}/build $ENV{LKDIR}/build/Debug)
		find_library( SSCD_LIB
				NAMES sscd.dylib sscd.lib sscd.so libssc.so
				PATHS $ENV{SSCD_LIB} $ENV{SSCDIR}/build/ssc $ENV{SSCDIR}/build/ssc/Debug)
		target_link_libraries(${SAM_EXE} debug ${SSCD_LIB} debug ${WEXD_LIB} debug ${LKD_LIB})
	endif()

    if (MSVC)
        if ("Release" IN_LIST CMAKE_CONFIGURATION_TYPES)
            unset(SHARED_LIB CACHE)
            find_library( SHARED_LIB
			    NAMES shared.lib
			    PATHS $ENV{SSCDIR}/build/shared/Release)
	        target_link_libraries(${SAM_EXE} optimized ${SHARED_LIB})
        endif()
        if ("Debug" IN_LIST CMAKE_CONFIGURATION_TYPES)
            unset(SHAREDD_LIB CACHE)
            find_library( SHAREDD_LIB
			    NAMES sharedd.lib
			    PATHS $ENV{SSCDIR}/build/shared/Debug)
	        target_link_libraries(${SAM_EXE} debug ${SHAREDD_LIB})
        endif()
    endif()
endif()

target_link_libraries(${SAM_EXE} ${wxWidgets_LIBRARIES})


if (UNIX)
	target_link_libraries(${SAM_EXE} -lm -lcurl)
elseif (MSVC)
	find_library( CURL_LIB
				NAMES libcurl.lib
				PATHS $ENV{WEXDIR}/build_resources/libcurl_ssl_x64/lib)
	target_link_libraries(${SAM_EXE} ${CURL_LIB} Winhttp)
endif()


find_package(ortools NO_MODULE REQUIRED)
target_link_libraries(${SAM_EXE} ortools::ortools)


#####################################################################################################################
#
# Target Installation
#
#####################################################################################################################

SET(CMAKE_SKIP_BUILD_RPATH)

if (UNIX)
    if (${CMAKE_PROJECT_NAME} STREQUAL system_advisor_model)
        set(SSC_SO $<TARGET_FILE:ssc>)
    else()
        set(SSC_SO $<IF:$<CONFIG:Debug>,${SSCD_LIB},${SSC_LIB}>)
    endif()
    if (APPLE)
        if(CMAKE_BUILD_TYPE STREQUAL "Debug")
            set(SSC_NAME sscd)
        else()
            set(SSC_NAME ssc)
        endif()
        if (SAMAPI_EXPORT)
            set(SSC_NAME "lib${SSC_NAME}.so")
        else()
            set(SSC_NAME "${SSC_NAME}.dylib")
        endif ()
        add_custom_command(
            TARGET ${SAM_EXE}
            POST_BUILD
            COMMAND rsync -a -v ${CMAKE_CURRENT_SOURCE_DIR}/deploy/* ${SAM_APP}/Contents
            COMMAND rm ${SAM_APP}/Contents/test_script_ow.lk
            COMMAND rm ${SAM_APP}/Contents/generate_test_json.lk
            COMMAND rm ${SAM_APP}/Contents/overwrite_all_defaults.lk
            COMMAND rm ${SAM_APP}/Contents/dummy.sam
            COMMAND mkdir -p ${SAM_APP}/Contents/runtime
            COMMAND mkdir -p ${SAM_APP}/Contents/runtime/bin
            COMMAND cp ${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/lhs.bin ${SAM_APP}/Contents/runtime/bin
            COMMAND cp $ENV{SSCDIR}/ssc/sscapi.h ${SAM_APP}/Contents/runtime
            COMMAND cp ${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/stepwise.bin ${SAM_APP}/Contents/runtime/bin
            COMMAND cp ${CMAKE_CURRENT_SOURCE_DIR}/build_resources/Info-${SAM_NAME}.plist ${SAM_APP}/Contents/Info.plist
            COMMAND mkdir -p ${SAM_APP}/Contents/Frameworks
            COMMAND cp ${SSC_SO} ${SAM_APP}/Contents/Frameworks
            COMMAND install_name_tool -id @executable_path/../Frameworks/${SSC_NAME} ${SAM_APP}/Contents/Frameworks/${SSC_NAME}
            COMMAND install_name_tool -change ${SSC_NAME} @executable_path/../Frameworks/${SSC_NAME} ${SAM_APP}/Contents/MacOS/${SAM_NAME}
        #    COMMAND install_name_tool -add_rpath @executable_path/../Frameworks/ ${SAM_APP}/Contents/MacOS/${SAM_NAME}  
        )
        if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/cec_degradation_arm64.bin")
            add_custom_command(
                TARGET ${SAM_EXE}
                POST_BUILD
                COMMAND cp "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/cec_degradation_arm64.bin" ${SAM_APP}/Contents/runtime/bin
            )
        endif()
        if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/cec_degradation_x86_64.bin")
            add_custom_command(
                TARGET ${SAM_EXE}
                POST_BUILD
                COMMAND cp "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/cec_degradation_x86_64.bin" ${SAM_APP}/Contents/runtime/bin
            )
        endif()
        if (NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/cec_degradation_arm64.bin"
            AND NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/osx/cec_degradation_x86_64.bin")
            message(WARNING "No macOS CEC degradation worker found in SAM/Sandia/osx")
        endif()
    else()
        add_custom_command(
                TARGET ${SAM_EXE}
                PRE_BUILD
                COMMAND rm -rf ${SAM_APP}/linux_64
                COMMAND mkdir -p ${SAM_APP}/linux_64
        )
        add_custom_command(
                TARGET ${SAM_EXE}
                POST_BUILD
                COMMAND rsync -a -v ${CMAKE_CURRENT_SOURCE_DIR}/deploy/* ${SAM_APP}
                COMMAND cp ${CMAKE_CURRENT_SOURCE_DIR}/Sandia/linux/lhs.bin ${SAM_APP}/runtime/bin
                COMMAND cp ${CMAKE_CURRENT_SOURCE_DIR}/Sandia/linux/stepwise.bin ${SAM_APP}/runtime/bin
                COMMAND cp $ENV{SSCDIR}/ssc/sscapi.h ${SAM_APP}/runtime
#                COMMAND cp -r ${CMAKE_CURRENT_SOURCE_DIR}/build_linux/GtkTheme ${SAM_APP}/linux_64
                COMMAND cp ${SSC_SO} ${SAM_APP}/linux_64
        )
        if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/linux/cec_degradation.bin")
            add_custom_command(
                    TARGET ${SAM_EXE}
                    POST_BUILD
                    COMMAND cp "${CMAKE_CURRENT_SOURCE_DIR}/Sandia/linux/cec_degradation.bin" ${SAM_APP}/runtime/bin
            )
        else()
            message(WARNING "CEC degradation worker not found in SAM/Sandia/linux")
        endif()

    endif()
else()
    set( LIBCURL_FILES
        dbghelp.dll
        libcurl.dll
        libeay32.dll
        libssh2.dll
        msvcp140.dll
        openssl.exe
        ssleay32.dll
        vcruntime140.dll
    )

    set(SAMEXE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/deploy/x64)

    foreach( file_i ${LIBCURL_FILES})
        add_custom_command(
        TARGET ${SAM_EXE}
        POST_BUILD
        COMMAND ${CMAKE_COMMAND}
        ARGS -E copy $ENV{WEXDIR}/build_resources/libcurl_ssl_x64/bin/${file_i} ${SAMEXE_DIR}
    )
    endforeach( file_i )

    if (${CMAKE_PROJECT_NAME} STREQUAL system_advisor_model)
        set(SSC_DLL $<TARGET_FILE:ssc>)
        set(SSC_LIB $<TARGET_FILE_DIR:ssc>/$<TARGET_FILE_BASE_NAME:ssc>.lib)
    else()
        set(SSC_DLL $<IF:$<CONFIG:Debug>,${SSCD_LIB},${SSC_LIB}>)
        string(REPLACE ".dll" ".lib" SSC_LIB ${SSC_DLL})
    endif()
    add_custom_command(
        TARGET ${SAM_EXE}
        POST_BUILD
        COMMAND ${CMAKE_COMMAND}
        ARGS -E copy ${SSC_DLL} ${SSC_LIB} ${SAMEXE_DIR}
    )
    add_custom_command(
        TARGET ${SAM_EXE}
        POST_BUILD
        COMMAND ${CMAKE_COMMAND}
        ARGS -E copy $ENV{SSCDIR}/ssc/sscapi.h ${CMAKE_CURRENT_SOURCE_DIR}/deploy/runtime
    )
    if (NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/deploy/runtime/bin/cec_degradation.exe")
        message(WARNING "CEC degradation worker not found in SAM/deploy/runtime/bin")
    endif()

    file(GLOB ORTOOLS_DLLS "$ENV{ORTOOLSDIR}/bin/*.dll")
    foreach( file_i ${ORTOOLS_DLLS})
        add_custom_command(
        TARGET ${SAM_EXE}
        POST_BUILD
        COMMAND ${CMAKE_COMMAND}
        ARGS -E copy ${file_i} ${SAMEXE_DIR}
    )
    endforeach( file_i )


endif()

