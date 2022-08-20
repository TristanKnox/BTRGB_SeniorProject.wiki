# PreProcessing

* ## Input Formate
  ![1-inputFormat](https://user-images.githubusercontent.com/43253719/164469224-898bd752-3009-4613-90c2-72b63183c1a7.png)

* ## Input Image Set
  ![2-input](https://user-images.githubusercontent.com/43253719/164469289-22c1c34b-0010-4b9a-91b4-a9cea6f64363.png)

* ## Bit Depth Scaling
  ![3-bitdepthScaling](https://user-images.githubusercontent.com/43253719/164469339-8bab56b3-7049-4e6c-a612-bc932fa3702a.png)

* ## Flat Fielding and Dark Current Correction
  ![4-flatFielding](https://user-images.githubusercontent.com/43253719/164469432-3e815d85-d35a-4e2c-9e9a-2ab3645ae76a.png)

* ## Calculating Tristimulus(XYZ) Values
  ![5-calcXYZ](https://user-images.githubusercontent.com/43253719/164469818-bebaccaa-e62d-4291-84d8-da7ee71720e5.png)

* ## Channel Registration
  ![6-regestration](https://user-images.githubusercontent.com/43253719/164469895-b05db61c-f6f6-4939-b3d2-9d2c46a442a2.png)

# Processing

* ## XYZ --> Lab* convertions
  ![1-xyz2lab](https://user-images.githubusercontent.com/43253719/164470127-b232acfa-9ce3-45c0-a963-c6a6ada40c74.png)

* ## DeltaE Calcuations
  **Note:** this project uses [lcms](https://www.littlecms.com/) to calculate DeltaE
  ![2-calcDeltaE](https://user-images.githubusercontent.com/43253719/164470998-e5f34ce1-f9c8-4f49-a738-4d7a2beecd4e.png)

* ## Color Transformation
  ![3-colorTransformation](https://user-images.githubusercontent.com/43253719/164471095-8f01a3d0-f8f0-4922-9d42-b64f4d52049f.png)
  ![4-colorTransformationContinued](https://user-images.githubusercontent.com/43253719/164471161-fbb5ee9d-f755-4554-81c7-8fa5cc603bb3.png)
  ![5-colorTransformationContinued](https://user-images.githubusercontent.com/43253719/164471181-16f6c915-6dfa-4c0b-ba98-6d33f910f2eb.png)

* ## Spectral Transformation
  ![6-spectralTransformation](https://user-images.githubusercontent.com/43253719/164471278-3015649a-bf30-41d0-8145-cd3abb0b7ed4.png)
  ![7-spectralTransformationContinued](https://user-images.githubusercontent.com/43253719/164471285-5386f5ab-70da-4302-9663-62314edebbe7.png)
  ![8-spectralTransformationContinued](https://user-images.githubusercontent.com/43253719/164471296-ecfd1969-bd1e-46cc-92a9-5c300e0ad58f.png)

# Rendering

* ## Computing Color Managed Image
  ![1-computingColorManagedImage](https://user-images.githubusercontent.com/43253719/164471800-4c3433a4-5a12-43a8-888e-e1c3711cc81a.png)
  ![2-computingColorManagedImage](https://user-images.githubusercontent.com/43253719/164471941-057356b5-c697-4f9d-bf77-bc63b613fb1d.png)

* ## Changing Color Space
  ![3-RGB2xyz](https://user-images.githubusercontent.com/43253719/164472148-3c6c3743-b4ad-43e9-81af-fa9e7515d1e4.png)

# Verification

* ## Color Transformation Accuracy
  ![1-accuracyOfColorTransformation](https://user-images.githubusercontent.com/43253719/164472275-e1a805bc-f8e1-4632-80b5-d58ec4650985.png)

* ## Spectral Transformation Accuracy
  ![2-accuracyOfSpectralTransformation](https://user-images.githubusercontent.com/43253719/164472350-f4baf54c-7ea9-4371-9045-88720cb4ff74.png)


# Spectral Picking
  ![1-spectralPicking](https://user-images.githubusercontent.com/43253719/164472389-0bb1e86b-ea98-403c-a930-08d869f35d99.png)


