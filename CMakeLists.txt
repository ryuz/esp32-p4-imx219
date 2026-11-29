cmake_minimum_required(VERSION 3.16)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
set(IMX219_IPA_JSON "managed_components/mushbraindave__esp_cam_sensor_imx/sensors/imx219/cfg/imx219_default.json")
idf_build_set_property(ESP_IPA_JSON_CONFIG_FILE_PATH "${IMX219_IPA_JSON}" APPEND)
project(imx219_uvc)
