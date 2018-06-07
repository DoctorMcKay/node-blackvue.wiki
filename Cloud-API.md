# Overview

POST requests should send the body with application/x-www-form-urlencoded

## Headers
- `bcsDate` - 20180607T031928Z
- `bcsSignature` - 32 bytes in hex TODO
- `bcsToken` - Seemingly-random string TODO
- `User-Agent` - Dalvik/2.1.0 (Linux; U; Android 8.1.0; Pixel XL Build/OPM4.171019.021.D1)

# Endpoints

## Login
POST https://api.blackvuecloud.com/BCS/user_login.php

### Request Body
- `email`
- `passwd` - Encrypted or hashed in some way TODO
- `mobile_uuid` - 15-character decimal number TODO
- `mobile_name` - Pixel XL
- `mobile_os_type` - android
- `app_ver` - 2.73
- `time_interval` - -300 TODO
- `logout_id` - Optional. Pass another session's ID to log it out. If you pass one of these it will not log you in, you'll need to make another login request once this succeeds to actually login.

### Response Body

JSON-encoded

- `resultcode` - Observed `BC_ERR_OK` and `BC_ERR_DUPLICATED`
    - `BC_ERR_DUPLICATED` - You're already logged in elsewhere
- `message` - Observed "Same ID already logged in" and "Success"
- `response` - Object
    - `logged in list` (note the spaces; not present if not logged in elsewhere)
        - `ids` - Array of objects
            - `id` - String containing the session ID
            - `mobile_name` - The name of the device
            - `mobile_os_type` - android
    - `logout_id` - If you're logging out another session, this is the logout_id you passed
    - `user_token` - Your user token, if login succeeded
    - `was_server` - "cal1.blackvuecloud.com"
    - `was_port` - "443"
    - `gps_server` - "green.blackvuecloud.com"
    - `gps_port` - "443"
    - `b2b_user` - false
    - `gps_tracking` - false
    - `geo_fenceing` - false
    - `gps_tracking_server` - "gpstrack.blackvuecloud.com"
    - `gps_tracking_port` - "443"
    - `geo_fence_server` - "geofence.blackvuecloud.com"
    - `geo_fence_port` - "4443"

## Get Device List
GET https://api.blackvuecloud.com/BCS/device_list.php

### Request URL Parameters
- `email`
- `user_token`

### Response Body
- `resultcode` - "BC_ERR_OK"
- `message` - "Success"
- `response`
    - `device list` (note the space)
        - `limit` - 1
        - `count` - 1
        - `real_count` - 1
        - `info` - Object
            - `valid` - "valid"
            - `model` - "DR900S-2CH"
            - `psn` - Some string
            - `active` - "on"
            - `dev_name` - Custom name given to it
            - `lb_server_name` - "cal2.blackvuecloud.com"
            - `lb_http_port` - "11002"
            - `lb_rtmp_port` - "12002"
            - `share_video` - "off"
            - `share_audio` - "off"
            - `share_dev_name` - "off"
            - `share_gps` - "off"
            - `fw_ver` - "1.001"
            - `dev_shared_cnt` - 0
            - `upload_server` - "upload-cal1.blackvuecloud.com"
            - `upload_port` - "443"

## Get Video List From Camera
GET https://lb_server_name:lb_http_port/proc/vod_list

### Request URL Parameters
- `email`
- `user_token`
- `psn`

### Response Body
- `filelist` - Array of strings of filenames

## Download File
GET https://lb_server_name:lb_http_port/proc/vod_file

### Request URL Parameters
- `email`
- `user_token`
- `psn`
- `filename`
- `vod_token` See [Get VOD Token](#get-vod-token)

### Response Body
The requested file.

You can download thumbnails without a vod_token. To request a thumbnail, take a filename of a video on the camera and replace its extension with "thm". The response content-type will be `image/thm`. Not clear at this moment what type it *actually* is.

The content-type will be image/mp4 if you want the full video.

You can append "S" to the filename just before the file extension to get a small, compressed video.

## Get VOD Token
GET https://lb_server_name:lb_server_port/app/vod_play_req.php

You need to use this to get a VOD token before you request a file from the camera.

### Request URL Parameters
- `email`
- `user_token`
- `psn`
- `filename`

### Response Body
- `vod_token`
- `vod_limit` - "300"
- `vod_usage` - "3"

## Get Cloud Video List
GET https://was_server:was_port/app/s3_filelist2.php

### Request URL Parameters
- `email`
- `user_token`
- `psn`

### Response Body
- `filelist` - Array of objects
    - `filename`
    - `exp` - "2019-05-07 06:28:37"
- `s3_usage` - "0.96" (in GB)
- `s3_usage_limit` - "10" (in GB)

The filelist also includes thumbnails (.thm) and small files (_NFS.mp4).

## Download Cloud File
GET https://was_server:was_port/app/user_s3_presigned_url.php

### Request URL Parameters
- `email`
- `user_token`
- `psn`
- `filename`

### Response Body
The full response is an S3 URL where the file can be downloaded.

## Delete Cloud File
GET https://was_server:was_port/app/delete_cloud_file.php

### Request URL Parameters
- `email`
- `user_token`
- `psn`
- `filename`

### Response Body
Nothing

## Get Event Auto-Upload Files
GET https://was_server:was_port/app/evt_lr_get_list.php

### Request URL Parameters
- `email`
- `user_token`
- `psn`

### Response Body
- `filelist` - Array of objects
    - `rid` - String containing recording ID
    - `filename`
    - `exp` - "2018-06-13 15:13:22"

## Download Event Auto-Upload File
GET https://was_server:was_port/app/evt_lr_get_file_url.php

### Request URL Parameters
- `email`
- `user_token`
- `psn`
- `rid`

### Response Body
- `fileInfo`
    - `rid`
    - `fileName`
    - `url` - S3 URL where the file can be downloaded

## Upload File To Cloud
GET https://lb_server_name:lb_http_port/app/s3_upload.php

### Request URL Parameters
- `email`
- `user_token`
- `psn`
- `filename`

### Response Body
Just the string "Success"

## Get Config File
GET https://lb_server_name:lb_http_port/proc/get_config

### Request URL Parameters
- `email`
- `user_token`
- `psn`
- `filename` - Either "config.ini" or "version.bin"