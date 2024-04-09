# OGA™Hub API Demo
Before your OGA™ Ownable Game Assets can be minted onto the blockchain for your players, you need to get those raw assets onto the OGA™Hub.  Follow this simple tutorial to get started.

## OGA™Hub API Documentation
Visit the [documentation of the API](https://ogahub.com/API/Docs).  The API is a set of HTTPS calls that can be performed by developers.  The documentation pages offer a live demo of the calls so you won't have to install anything additionally to move forward.

The first step is to have an asset ready.  Simply take a PNG image file and upload it through the [/AddAsset/v1/](https://ogahub.com/API/AddAsset/v1/) API call.  If you don't have an asset ready yet, or just want to test the API without your own assets yet, you can download any image from a [web search](https://www.google.com/search?q=video+game+assets&sca_esv=dbfc0a3352e492de&sca_upv=1&rlz=1C1CHBF_enCA982CA982&udm=2&biw=2190&bih=1250&sxsrf=ACQVn090eakjnC6vOqOhJYc_2kusBMZbuQ%3A1712683397503&ei=hXkVZsGoHqLcptQPrOqmmAk&ved=0ahUKEwiB_5Ts0rWFAxUirokEHSy1CZMQ4dUDCBA&uact=5&oq=video+game+assets&gs_lp=Egxnd3Mtd2l6LXNlcnAiEXZpZGVvIGdhbWUgYXNzZXRzMgUQABiABDIGEAAYBRgeMgcQABiABBgYMgcQABiABBgYSOMMUIwGWK4LcAJ4AJABAJgBQKAB6AKqAQE2uAEDyAEA-AEBmAIIoAL2AsICChAAGIAEGIoFGEPCAgQQIxgnwgIGEAAYCBgemAMAiAYBkgcBOKAH-B0&sclient=gws-wiz-serp).  Drag-and-drop the image into the field and observe the API call output.

![image](https://github.com/NineTalesDigital/ogalib/assets/151403/7b7de066-c787-4c1a-b11b-9406de03b45a)

You can see that the file was uploaded successfully by observing the output.  This is a JSON object, and it contains the asset ID.  In this case, the asset ID is 2161, and this will be used in the upcoming parts of this tutorial.

### Getting the Asset
Head over to the next API call [/GetAssetInfo/v1/](https://ogahub.com/API/GetAssetInfo/v1/).  Enter the asset ID generated from the first step, which in this example was 2161.

![image](https://github.com/NineTalesDigital/ogalib/assets/151403/4ae4b7c7-0f42-4ac7-a700-80a90598c2b6)

We can see from the output as a JSON object that there is information about the asset and how it can be downloaded.  The "url" field will contain the link that your game can use to download the asset file.  The asset can be downloaded as raw data via the ogalib for use in your game engine.

## Asset Browser
One of the projects available in the ogalib package is the Asset Browser.  This is an application implemented with ogalib and Prime Engine.  The ogalib is utilized to download the asset data, and the Prime Engine is utilized to display the asset.  Once compiled and run, you can enter the asset ID (which was 2161 in this example) manually into the application to display it.




