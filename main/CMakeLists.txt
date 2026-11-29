idf_component_register(SRCS "uvc_example.c"
                       REQUIRES esp_video usb_device_uvc esp_timer)

if(NOT EXISTS "${PROJECT_DIR}/${IMX219_IPA_JSON}")
    message(FATAL_ERROR "IMX219 ISP tuning file not found: ${IMX219_IPA_JSON}")
endif()
