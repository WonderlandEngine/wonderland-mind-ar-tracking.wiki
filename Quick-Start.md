### Pre-requisite

Prepare target images and compile them into `.mind` file using this compiler tool:

https://hiukim.github.io/mind-ar-js-doc/tools/compile

### 1. Import MindAR library

i. Open `Project Settings`

ii. Check `customIndexHtml`

iii. Open the newly generated `index.html` in the root directory and add this line inside <head>

`<script src="https://cdn.jsdelivr.net/npm/mind-ar@1.1.4/dist/mindar-image.prod.js"></script>`

### 2. Disable VR
i. In `Project Settings`, uncheck "enable" under VR section

### 3. Add wonderland-mindar image tracking script

i. Create a `js` folder (if not already), and copy and paste the component script (i.e. https://github.com/WonderlandEngine/wonderland-mind-ar-tracking/blob/main/dist/image-tracking.js) inside this folder.

ii. Open `Project Settings` again, and add this newly created js folder under the `Javascript` section. (if not already)

### 4. Add an ARCamera object

i. In the editor, add a new Object `View (Camera)` under `root`. Optionally renamed it to `ARCamera`

ii. Attach a new component `image-tracking` to this ARCamera object. If step 3 is done properly, you should see this component.

iii. Expand the `image-tracking` component, set the `mindPath` parameter to the path of the compiled MindAR target file, i.e. `targets.mind` file. For example, you can put the `targets.mind` file under `static` folder under the root directory, and then set his parameter to `./targets.mind` 

### 5. Create a Video Plane (for the webcam background video)

i. Add a new Object `Mesh` under `ARCamera`. Optionally renamed it to `VideoPlane`

ii. In the `Mesh` component, select `Primitive Plane` for mesh.

iii. Again in the `Mesh` component, assign a material with a `Flat Opaque Textured` pipeline. You can create a new material for that, or if you don't mind, just use the `DefaultFontMaterial`, then change the pipeline to `Flat Opaque Textured`.

iv. Open the `image-tracking` component of the `ARCamera` again, and assign this newly created `VideoPlane` to the `VideoPane` parameter

### 6. Create a Tracking Target 

i. Add a new Empty Object under `ARCamera`. Optionally renamed it to `TrackingTarget 0`

ii. Attach a new component `image-tracking-target` to this object. If step 3 is done properly, you should see this component.

iii. Expand the `image-tracking-target` component, assign the `ARCamera` object to the `arCamera` parameter

iv. `targetIndex` is the index of the target images in the `targets.mind` file. If you only have one target, it should be `0`.

p.s. You can add as many targets as you want, and assign different `targetIndex`

### 7. Add AR content

i. Add any contents you want under those `TrackingTarget`s

## Result

If everything is set correctly, the position/rotation/scale of `TrackingTarget`s objects will be updated continuously. So your AR contents will be anchored on top of the target images. 1 unit of size corresponds to to width of the target image. For example, if you attach a plane with 1 unit of width and 1 unit of height. You should see a square anchored at the center of the target, having the same width.

The webcam video will be displayed on your VideoPlane as well.

## Sample

Checkout https://github.com/WonderlandEngine/wonderland-mind-ar-tracking/tree/main/examples/image-tracking for a minimal example
