Communication between the front end and backend is done using the TCP via local WebSockets. All messages sent are in the JSON format and are structured as defined by our API below.

## **Requests:** 
All requests are sent from the frontend to the backend and use the same general structure that includes
  * “RequestId”: the key for connecting a response back to a request
  * “RequestType”: a key for identifying what is being requested 
  * “RequestData”: a json object containing relevant data for each specific request.

  <br>The following outlines all Requests built into our system.

* ### HalfSizePreview:
    Requests the loading of a half-sized preview of any number of images
    ```
    {
        "RequestID": <int>,
        "RequestType": "HalfSizePreview",
        "RequestData": {
            "names": ["<full file path img1>”, …]
        }
    }
    ```

* ### Thumbnails: 
    Requests the loading of any number of thumbnail images
    ```
    {
        "RequestID": <int>,
        "RequestType": "Thumbnails",
        "RequestData": {
            "names": ["<full file path img1>”, …] 
        }
    }
    ```

* ### Process:
    Request the processing of input images
    ```
    {
        "RequestType": "Process",
        "RequestID": <uniqe ID number>,
        "RequestData": {
        "images": [
            {"art":"<file path>", "white":"<file path>", "dark": "<file path>" },
            {"art":"<file path>", "white":"<file path>", "dark": "<file path>" }
            // An optional “target”:”<file path> can be included in both if the user chooses to include a target image separate from the art 
        ],
        “destinationDirectory”:"<path>",
        “sharpenString”: <"N", "H", "M", or "L">,
        "targetLocation": {
            //NOTE: positions are normal to the top left corner of image
            "top": <normalized y position of top of target>,
            "left": <normalized x position of left side of target>,
            "bottom": <normalized y postion of bottom of target>,
            "right": <normalized x position of right side of target>,
            "cols": <target colum count>,
            "rows": <target row count>,
            “size”: <normalized sample size>,
            “whitePatch”: {“row”: <index>, “col”: <index>},
            "refData": {
                "name": “<full_path>",
                "standardObserver": <1931 or 1964>,
                "illuminants": <"D50", "A", or "D65">>
            },
        },
        // Optional “verificationLocation is only included if user includes a verification target
        "verificationLocation": {
            // Uses the same structure as the “targetLocation” above
        },
        
        }
    }
    ```
* ### Reports:
    Request report information on results from a previously processed set of images
    ```
    {
        "RequestID": <int>​,
        "RequestType": "Reports",
        "RequestData": {
            “name”: <full path to project file>
        }
    }
    ```

* ### ColorManagedImage: 
    Request the loading of a full-sized image created from a previously processed set of images
    ```
    {
        "RequestID": <int>​,
        "RequestType": "ColorManagedImage",
        "RequestData": {
            “name”: <full path to project file>
        }
    }
    ```

* ### SpectralPicker: 
    Request the estimated spectral reflectance of a group of selected pixels
    ```
    {
        "RequestID": <int>​,
        "RequestType": "SpectralPicker",
        "RequestData": {
            “name”: <full path to project file>
            “coordinates”: {“x”: <relative value>,“y”:  <relative value>},
            “size”: <relative size>
        }
    }
    ```

## Responses: 
All responses are sent from the backend to frontend and use the same general structure that includes

  * “RequestId”: the key for connecting the response back to a request
  * “ResponseType”: a key for identifying what type of response it is
  * “ResponseData”: a json object containing relevant data for each specific response.
  
The following outlines all Responses built into our system.<br>
**NOTE:** the entirety of the response API is built into the [CommunicationsObj](https://github.com/TristanKnox/Imaging-Art-beyond-RGB/wiki/Backend-Overview#communicationsobj), if one has access to a comms object any one of the responses outlined below can be formated and sent simply by using the appropriate method call.

* ### ImageBase64: 
    Sends base64 representations of images
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "ImageBase64",
        "ResponseData": {
            "dataURL": "<base64 representation of image>",
        ​​	"name": "<key identifying the image>"
        }
    }
    ```
* ### ImageBinary:
    Sends binary representations of images
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "ImageBinary",
        "ResponseData": {
            "type": "image/png" <MIME type>,
        ​​    "name": <key identifying the image>
        }
    }
    ```
    **NOTE:** This message only informs the frontend to expect binary data and does not actually include the binary data. The binary data is sent in separately. The *public* `send_binary(btrgb::Image*, btrgb::image_quality)` method in `CommunicationsObj` handles this automatically for the caller.

* ### Progress: 
    Send image processing progress as a normalized percentage
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "Progress",
        "ResponseData": {
            "value": <0 to 1 inclusive>,
            "sender": <name of component sending progress>
        }
    }
    ```

* ### Info: 
    Send general information, primarily used for debugging
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "Info",
        "ResponseData": {
            "message": "<msg text>",
            "sender": "<name of sender>"
        }
    }
    ```

* ### Error: 
    Send error messages. Note: critical errors imply that the sending process has halted and cannot recover.
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "Error",
        "ResponseData": {
            "message": "<msg text> ",
            "sender": "<name of sender> ",
            “critical”:<boolean>

        }
    }
    ```

* ### Reports: 
    Send report processing results.
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "Reports",
        "ResponseData": {
            “reportType”: “Calibration”  //Allows for alternate for “Verification”
            “reports”: <json of report obj>
        }
    }
    ```

* ### PipelineComponents: 
    Send a complete list of image processing components included in the current execution of the image processing pipeline
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "PipelineComponents",
        "ResponseData": {
            “components”: <json representation of component list>
        }
    }
    ```

* ### PostCalirbation: 
    Inform frontend that image processing is complete and where the results can be located.
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "CalibrationComplete",
        "ResponseData": {
            “path”: <results_path>
        }
    }
    ```

* ### SpectralPicker: 
    Send estimated spectral reflectance, in response to a SpectralPicker request
    ```
    {
        "RequestID": <int>​,
        "ResponseType": "SpectralPicker",
        "ResponseData": {
            “spectrum”: [36] <array of 36 float values between 0 and 1>
        }
    }
    ```
