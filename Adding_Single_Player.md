# Problem statement:
 To Add a single-player and add it to the database

# Events:
 * onProvideName()
 * onProvideDob()
 * onProvideBasePrice()
 * onProvideImageSrc()
 * onSelectRole()
 * onSelectBattingStyle()
 * onSelectBowlingStyle()
 * onSelectOrigin()
 * onSelectCapped()
 * onSubmit()

# onProvideName()

 ## Possibilities
    * nameLengthIsNotWithinRange()
    * nameContainsUnsupportedCharacter()
    * nameIsSupported()

***

# onProvideDob()

  ## Possibilities
      * unsupportedStringProvided()
      * dateWithDifferentFormat()
      * dateWithRequiredFormat()

***

# onProvideBasePrice()

  ## Possibilities
      * priceNotWithinRange()
      * containsUnsupportedCharacter()
      * providedValidBasePrice()

***

# onProvideImageSrc()

  ## Possibilities
      * providedInvalidImageSrc()
      * providedValidImageSrc()
      * imageWithUnsupportedDimensions()

***

# onSelectRole()

 ## Possibilities
      * selectedBatsman()
      * selectedBowling()
      * selectedAllRounder()
      * selectedWicketKeeper()

***

# onSelectBattingStyle()

  ## Possibilities
       * selectedRightHanded()
       * selectedLeftHanded()

***

# onSelectBowlingStyle()

  ## Possibilities

         * selectedRightArmFast()
         * selectedRightArmFastMedium()
         * selectedRightArmMedium()
         * selectedRightArmMediumFast()
         * selectedLeftArmMedium()
         * selectedLeftArmMediumFast()
         * selectedLeftArmFast()
         * selectedLeftArmFastMedium()
         * selectedRightArmOffBreak()
         * selectedRightArmLegBreak()
         * selectedLeftArmOffBreak()
         * selectedLeftArmLegBreak()
         * selectedLeftArmOrthodox()
         * selectedLeftArmChinaMan()
         * selectedRightArmOrthodox()
         * selectedRightArmChinaMan()

***

# onSelectOrigin()

  ## Possibilities
       
***

# onSelectCapped()

  ## Possibilities
      * selectedCapped()
      * selectedUnCapped()

***

# onSubmit()

  ## Possibilities
      * withoutInternet()
      * withInternet()