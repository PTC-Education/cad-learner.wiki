**General notes for preparing questions:**
- Avoid adding feature(s) that result in a change of less than 0.5% of the total mass, volume, and surface area of the part. The error tolerance that is granted for model evaluation is set to be 0.5%, accounting for any numerical error in Onshape's geometric solver. Therefore, missing feature(s) that result in less than 0.5% change of the part's properties will not be detected by the app. 
- When multiple parts are evaluated within the same Part Studio, avoid having parts with properties that are very closed to each other numerically. When evaluating, all parts' properties are first sorted in order, and they are then compared and checked in order. Parts with very similar mass properties may result in different ordering when minor numerical errors are presented by Onshape's geometric solver. 

To create and add questions to this project through the `Questioner` app, here are the question types that are currently supported: 
- Single-part part studio questions ([SPSS](#single-part-part-studio-questions))
- Multi-part part studio questions ([MPSS](#multi-part-part-studio-questions))

## Single-Part Part Studio Questions 

Every question should be prepared with two Onshape documents: one for the (internal) **source** model and one for the **public** version. 

For the **source version**: 
- The reference part should be built in this document 
- Material of the part should be assigned 
- This model should NOT be made public and should NOT be shared with anyone other than the question creator(s) 

In the **public version**, there should be 3 - 4 elements, and they should also be prepared/created in the following order: 
1. A *reference Part Studio* where the reference part should be imported from the source document as a derived feature. This reference Part Studio should show the expected solution to the question, while importing as a derived feature (from a non-public document) hides the original feature list. 
2. An *industry-standard manufacturing drawing* created in an Onshape Drawing using the reference Part Studio. All geometric dimensions and the material type should be created and labelled as if this is an official question for the Onshape certification exam. 
3. (Optional) An *alternative format of the manufacturing drawing in portrait form*. Since the app will be opened by the users as a right-panel extension in their Onshape documents, images (the question drawings) are most likely better presented in a portrait style. However, all dimensions and the material type should be the same. 
4. Export the drawing element of the portrait format (the standard format if the portrait format is not available) as a *JPEG image* and store it as a new element (tab) within the same Onshape document. Once the question is added to the app through the admin portal, an API request will be called to retrieve this image from the document to be presented in the app's page. 

After preparation of all points listed above, (1) create a *version* and (2) make ONLY the **public version** to be public (**view-only**) through link sharing. The users will be directed to the public version (if they choose to) to view the drawings in more details. Then, the question can be added through the admin portal of the app following the instructions on the website. 

## Multi-Part Part Studio Questions 

Every question should be prepared with two Onshape documents: one for the (internal) **source** model and one for the **public** version. 

For the **source version**: 
- All reference parts should be built in this document 
- Material of all parts should be assigned 
- This model should NOT be made public and should NOT be shared with anyone other than the question creator(s) 

In the **public version**, there should be 3 - 5 elements, and they should also be prepared/created in the following order: 
1. A *reference Part Studio* where the reference part should be imported from the source document as either one derived feature or various derived features (one for each part). This reference Part Studio should show the expected solution to the question, while importing as derived feature(s) (from a non-public document) hides the original feature list. 
2. (Optional) A *starting Part Studio* where all starting parts should be imported as derived feature(s). When the users start an MPPS question, all parts in this starting Part Studio will be packed and imported to the user's working Onshape document with one derived feature. The number of parts will still be the same. If a starting Part Studio is not used/needed, simply leave the `Starting element ID` field blank in the admin portal of the app. 
2. An *industry-standard manufacturing drawing* created in an Onshape Drawing using the reference Part Studio. All geometric dimensions and the material type should be created and labelled as if this is an official question for the Onshape certification exam. 
3. (Optional) An *alternative format of the manufacturing drawing in portrait form*. Since the app will be opened by the users as a right-panel extension in their Onshape documents, images (the question drawings) are most likely better presented in a portrait style. However, all dimensions and the material type should be the same. 
4. Export the drawing element of the portrait format (the standard format if the portrait format is not available) as a *JPEG image* and store it as a new element (tab) within the same Onshape document. Once the question is added to the app through the admin portal, an API request will be called to retrieve this image from the document to be presented in the app's page. 

After preparation of all points listed above, (1) create a version and (2) make ONLY the **public version** to be public (**view-only**) through link sharing. The users will be directed to the public version (if they choose to) to view the drawings in more details. Then, the question can be added through the admin portal of the app following the instructions on the website. 