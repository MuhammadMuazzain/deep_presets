# Deep Preset: Blending and Retouching Photos with Color Style Transfer (WACV'2021)

- Ubuntu 16.04
- Pillow
- [PyTorch](https://pytorch.org/) >= 1.1.0
- Numpy
- gdown (for fetching pretrained models)

## Get Started
### 1. Clone this repo
```
git clone https://github.com/MuhammadMuazzain/deep_presets.git
cd deep_preset
```

### 2. Fetch our trained model
```
./models/fetch_model_wPPL.sh
```

```
./models/fetch_model_woPPL.sh
```

## Blending and Retouching Photos
Run our Deep Preset to stylize photos as:
```
CUDA_VISIBLE_DEVICES=0 python run.py \
    --content ./data/content/ \
    --style ./data/style/ \
    --out ./data/out/ \
    --ckpt ./models/dp_wPPL.pth.tar \
    --size 512x512 
```

Where `--size` is for the photo size _[Width]_x_[Height]_, which should be divisible by 16.
Besides, `--size` set as `352x352` will activate the preset prediction.

In case of only preset prediction needed, please add `--p` as:
```
CUDA_VISIBLE_DEVICES=0 python run.py \
    --content ./data/content/ \
    --style ./data/style/ \
    --out ./data/out/ \
    --ckpt ./models/dp_woPPL.pth.tar \
    --p
```
After processing, the predicted preset will be stored as a JSON file revealing how Lightroom settings are adjusted, as follows:

```
{
    "Highlights2012": -23,
    "Shadows2012": 4,
    "BlueHue": -8, 
    "Sharpness": 19, 
    "Clarity2012": -2
    ...
}
```

## Cosplay Portraits
![Alt Text](https://minhmanho.github.io/deep_preset/images/cp.jpg)
Photos were taken by _Do Khan_ (taking the subject in the top-left one) and the first author (others).

## Regarding training data
I planned to share the dataset and Lightroom Add-ons publicly.
However, I don't have much time for it these days.
Uploading the whole dataset is inefficient since it is about **~500GB**.
Afterward, you will need to script Lightroom (or create a Plugin/Add-ons) to generate other styles.

*(You can refer to these ugly lines of code)*
```
local catalog = LrApplication.activeCatalog()
local photos = catalog:getTargetPhotos()
local catalog_folder = LrPathUtils.parent(catalog:getPath())

pfolder = "<folder containing json presets>"
outfolder = "<out folder>"
for i=1,500,1 do
    pdir = pfolder .. tostring(i) .. ".json"
    local file = io.open(pdir, 'r')
    if file then
        local contents = file:read( "*a" )
        p = json.decode(contents);
        io.close( file )
    else
        p = nil
    end

    for j, photo in ipairs(photos) do
        catalog:withWriteAccessDo ("Apply preset", function()
            local tmp = LrApplication.addDevelopPresetForPlugin( _PLUGIN, "Preset " .. tostring(i), p)
            photo:applyDevelopPreset (tmp, _PLUGIN)
        end)
    end
    local _out = outfolder .. tostring(i)
    LrFileUtils.createDirectory(_out)
    exportImage.exportPhotos(photos, _out)
```

Please check [Adobe Lightroom software development kit (SDK)](https://www.adobe.io/lightroom-classic/) for more details.

## Regarding the training code
(Updated 01/20/2024) In the past, I refrained from sharing training codes due to their associated costs. However, in response to the growing interest in the training code for this project. Please note that it is not executable, as I have removed certain personal information and haven't verified it again.


## Acknowledgements
I would like to thank:
- _Do Khan_ for the photos of [_Duyen To_](https://twitter.com/Jinnie0159).

- _digantamisra98_ for the [Unofficial PyTorch Implementation of EvoNorm ](https://github.com/digantamisra98/EvoNorm)
```
Liu, Hanxiao, Andrew Brock, Karen Simonyan, and Quoc V. Le. "Evolving Normalization-Activation Layers." 
arXiv preprint arXiv:2004.02967 (2020).
```

## License
Our code and trained models are for non-commercial uses and research purposes only.

## Contact
If you have any questions, feel free to contact me (maintainer) at [muhammadmuazzain07@gmail.com](mailto:muhammadmuazzain07@gmail.com)
