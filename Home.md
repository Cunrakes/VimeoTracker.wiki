## Table of contents
* **[Getting started](#getting-started)**
* **[Options](#options)**
    * allow_seek
    * completed_at
    * initial_seek_limit
    * seek_detection_threshold
    * update_url
    * update_method
    * update_datatype
    * update_success_callback
    * update_error_callback
* **Methods**
    * setOption
    * sendUpdate
* **Events**
    * init_begin
    * init_end
    * unallowedSeekDetected
    * videoDurationFetched
    * videoTitleFetched
    * videoIdFetched
    * videoPlayed
    * videoPaused
    * videoCompleted
    * videoIdFetched
    * videoIdFetched

***

## Getting started
Just call the plugin with the desired option on the Vimeo video's iframe's parent. If the Vimeo API isn't already loaded, the plugin will load it directly from Vimeo's website.

Here's an example:

    <div class="video-container">
        <iframe src="video-url" width="500" height="280" frameborder="0">
    </div>
    <script>
        $(".video-container").vimeoTracker({ option: value });
    </script>

***

## Options
### allow_seek 
_boolean_<br>
**Default value:** true<br>
**Description:** Whether or not forward seeking (moving forward by clicking in the timeline) should be disabled. Even if seeking is disallowed, users can still seek through parts of the videos they have already watched. An initial seeking limit can be set with the _initial_seek_limit_ option.

### completed_at 
_float_<br>
**Default value:** 1.0<br>
**Description:** Percentage of the video's duration at which the video can be marked as completed.

### initial_seek_limit 
_integer_<br>
**Default value:** 0<br>
**Description:** Point in time (in seconds) up to which the user can seek forward to initially. This is only used if allow_seek is set to false.

### seek_detection_threshold 
_integer_<br>
**Default value:** 2<br>
**Description:** Number of seconds between the current time and the last known current time that is considered as seeking. This is only used if allow_seek is set to false.

### update_url 
_string_<br>
**Description:** URL at which the default ajax update request is sent.

### update_method 
_string_<br>
**Default value:** true<br>
**Description:** Method of sending the data for the update request (get or post). Only used if update_url is set.

### update_datatype 
_string_<br>
**Default value:** true<br>
**Description:** Expected data type for the update request. Only used if update_url is set.

### update_success_callback 
_function(vimeoTracker_instance, received_data)_<br>
**Description:** Callback called when the update request is received successfully. Only used if update_url is set.

### update_error_callback 
_function(vimeoTracker_instance, received_data)_<br>
**Description:** Callback called when the update request fails. Only used if update_url is set.


# To be completed.