# Metadata Information

Filmvert has the ability to add some simple metadata fields to images/rolls while processing. All user-parameters, as well as the metadata fields are saved into the final image when exporting. It is saved as a JSON-formatted string, stored in the "Image Description" tag to have the highest compatibility across image formats.


## Sidecar XMP
Filmvert will save all changes to images as a .xmp sidecar file. This sidecar file remains Lightroom compatible, but beware that Lightroom may try to overwrite the changes in the file. It is recommended to save the roll-wide .fvi file to prevent losing image settings.

This sidecar file is loaded on import, so all inversion parameters, as well as metadata settings are imported from this file.

## Image Metadata
![imageMetaEdit](images/ImageMetaEdit.png)
### Exporting Image Metadata
Image-specific metadata can be exported as a single .fvi file containing the inversion parameters, as well as the metadata. This can be useful for creating metadata "Presets" of known camera, lens, and film stock options for consistency across images.
### Importing Image Metadata
![imageMetaImport](images/ImageMetaApply.png)
Any image file (with valid EXIF data), XMP sidecar file, or image-specific .fvi file can be imported and applied to one or more selected image(s). This enables re-loading inversion parameters from a final export to apply back to the source file, importing metadata from a 'metadata preset', or anything inbetween.

## Roll Metadata
![rollMetaEdit](images/RollMetaEdit.png)
The Roll-wide metadata edit window enables the renaming of a roll, changing the roll's working directory, and modifying any particular field to apply across all images. Should there be any images with differing values, the text field will indicdate that. Applying a change in that field will overwrite the field in all images.

### Exporting Roll Metadata
- CSV: Roll-based metadata can be exported to a CSV file for integration with other metadata tracking workflows. This CSV will exclude the user-parameters. The CSV file is saved to the roll directory

- FVI: A single roll-wide .fvi file can be exported containing both metadata, as well as user-parameters. This serves as a sort of pseudo-project file per-roll. This file can be useful if Lightroom (or any other application) overwrites the XMP sidecar file. Roll-wide .fvi files are automatically saved out if **Save Roll** or **Save All** are selected from the **File** menu. Otherwise from **Metadata**->**Export Roll Metadata**

### Importing Roll Metadata
![rollMetaApply](images/RollMetaApply.png)
A full-roll .fvi file can be imported, and applied to the current roll. The images from the import are matched to the loaded images in the roll based on filename. A selection of matched images, and whether or not to apply the selected metadata, as well as the options to apply are available on import.
