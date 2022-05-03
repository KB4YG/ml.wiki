# Getting Started
## Install
There are a view dependecies that can be tricky to install. Tensorflow lite is one of them, which currently does not support Python 3.10+. Tested on linux, pythom 3.9

```bash
# Requires the latest pip
pip install --upgrade pip

#install cv2 for image processing
pip install opencv-python
pip install numpy

# Install tensorflow
pip install tensorflow
pip install tflite_support>=0.3.0

# install local package objdetection must clone and cd into the repo
pip install -e .
```

## Usage
<details>
  <summary>Args</summary>
  <ul>
    <li>IMG_PATH #(REQUIRED) Path to .png or .jpg image</li>
    <li>MODEL_NAME #(REQUIRED) Name of one of the models listed in the `obj_detection/models` directory</li>
    <li>MIN_CONF_LEVEL #(OPTIONAL) minimum confidence level to accept (float 0-1), default 0.5</li>
    <li>GRAPH_NAME #(OPTIONAL) name of .tflite file, default detect.tflite</li>
    <li>LABELMAP_NAME #(OPTIONAL) name of label file, default labelmap.txt</li>
    <li>SAVED_IMG_PATH #(OPTIONAL) Where or not to save image with detection boxes, default null </li>
    <li>COORDS #(OPTIONAL) Where or not to return coordinates of detect object, default False </li>
  </ul>
</details>

```python
  from obj_detection import objDetection
  
  result = objDetection(model_name, img_path)
  print("Number of vehicles: ", result["vehicles"])
  print("Number of pedestrians: ", result["pedestrians"])
  print("Number of objects: ", result["objects"])
  print("Error: ", result["error"])
```

### Using a custom model

To train a custom model checkout the train a model wiki page. Once you have your model trained you'll need to put it int he following format:
``` bash
MODEL_NAME/
|--- detect.tflite # must be named detect otherwise you'll need to pass the name via GRAPH_NAME
|--- labelmap.txt # Can be omitted if using a TFLite file that contains metadata.
|--- info.txt # Optional - model details such as source, etc.
```

Your model should include the following output_details: <br>
[0] - Bounding box coordinates of detected objects <br>
[1] - Class index of detected objects <br>
[2] - Confidence of detected objects <br>

# Design Details

## Parameters

<summary> Parameters </summary>
  <ul>
    <li>IMG_PATH #(REQUIRED) Path to .png or .jpg image</li>
    <li>MODEL_NAME #(REQUIRED) Name of one of the models listed in the `obj_detection/models` directory</li>
    <li>MIN_CONF_LEVEL #(OPTIONAL) minimum confidence level to accept (float 0-1), default 0.5</li>
    <li>GRAPH_NAME #(OPTIONAL) name of .tflite file, default detect.tflite</li>
    <li>LABELMAP_NAME #(OPTIONAL) name of label file, default labelmap.txt</li>
    <li>SAVED_IMG_PATH #(OPTIONAL) Where or not to save image with detection boxes, default null </li>
    <li>COORDS #(OPTIONAL) Where or not to return coordinates of detect object, default False </li>
  </ul>

## Returns
Returns a object with the following fields: <br>
"vehicles": 3, # total vehicles detected <br>
"pedestrians": 0, # total pedestrians detected <br>
"confidence-threshold": 0.5 # min confidence level allowed <br>
"objects": [] # list of objects detected <br>
            &emsp;&emsp; "name": car # Name of object <br>
            &emsp;&emsp; "confidence": 65.2 # confidence for this object <br>
            &emsp;&emsp; "coord": {} # coordinates of detection box <br>
"error": # Empty if no error was found otherwise contains error code <br>

<details>
  <summary>Sample responce:</summary>
<pre>
<code>
{
    "vehicles": 3, # total vehicles detected
    "pedestrians": 0, # total pedestrians detected 
    "confidence-threshold": 0.5 # min confidence level allowed
    "objects": [ # list of objects detected
         {'name': 'car',  # obj name: car, person, ect
         'confidence': 0.65625,  # confidence for this object
         'coord': {'p1': {'x': 165, 'y': 413},  # coordinates, two points, bottom left, top right
                      'p2': {'x': 794, 'y': 646}}
          } ...],
 }
</code>
</pre>
</details>

### Errors

<dl>
  <dt>"No labelmap found"</dt>
  <dd>No labelmap in metadata and no labelmap.txt found, check that your have label data</dd>

  <dt>"Invalid model-metadata path"</dt>
  <dd>detect.tflite was not found in model folder. Check that your calling the right model or that you've reinstalled the package after adding a custom model</dd>

  <dt>"Invalid model-metadata output details..."</dt>
  <dd>Your probably using TFLite Model meant for JS or Dart</dd>
</dl>

 

