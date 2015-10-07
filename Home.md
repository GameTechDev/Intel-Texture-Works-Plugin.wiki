# Welcome to the ITS-Beta-Test wiki!

Intel is working to extend Photoshop* to take advantage of the latest image compression methods (BCn/DXT) via plugin. The purpose of this plugin is to provide a tool for artists to access superior compression results at optimized compression speeds within Photoshop*.

## Benefits
* Access to hardware supported superior compression results
* Compression at optimized speeds
* Previewing and convenience features to aid productivity
* Runs within established content tool
* Pluggable architecture for future compression schemes

# Key Features
* Multiple image format support for BCn,
* Save with DirectX10 extended header for sRGB
* Read DirectX10 extended header DDS files into Photoshop*
* Choice of Fast and Fine (more accurate) compression
* Support for alpha maps, color maps, normal maps
* Support for cube maps with BCn compression
* Load/Edit mipmaps levels as layers - Repack mipmaps upon save
* Real-time preview to visualize quality trade-offs
* Photoshop Batch/Action support
* Save plugin settings as Presets
* Extensible

## FAQ
**Q: Why do We Still Need Texture Compression?**

**A:** Demand for more realism in games via textures has increased with every new graphics hardware improvement. Effective texture memory management (compression), is still required to keep pace with this demand.


**Q: How can I Minimize Artifacts/Errors?**

**A:** Higher bit depths and/or finer (slower) compression formats (e.g. BC7 fine)


**Q: Why Would I Use BCn over Lossless PNG?**

**A1:** PNG, JPG, etc. saves disk space and transmission time over the internet but have no impact on optimizing textures for use in graphics hardware memory whatsoever

**A2:** BCn optimizes textures for real-time use in graphics memory and saves space on disk. However, not all applications can read/load the newer BCn compression formats - This free sample code will allow you to implement optimized BCn in your app.


**Q: Once I have a .DDS with BCn What do I do With it?**

**A:** You can assign the texture to your object in any app that supports the chosen BCn format

**Q: What Game Engines Support DDS?**

**A1:** Unreal offers BC7 as a texture compression option on build

**A2:** Maya 2015+ supports BC7 in Viewport2.0


**Q: Is There Support for DX 11.3 and DX12?**

**A:** Yes the newer BCn formats are supported in DX11.2 and DX12


**Q: How do I Know What Compression is Best for What?**

**A:**  See Export Formats table below


**Q: What are the HW requirements for BCn**

**A1:** Older graphics (< DX10) won't support newer BC6 and BC7

**A2:** Low power graphics like PowerVR don't support BC compression


**Q: Is a Mac version available**

**A:** No, not at this time

