# Summary
Add a feature where risk components can manually inputted (much like using the base risk assessment spreadsheet) for video-only assessments, so that the assessment (that is consistent with sensor-based assessments) can be analyzed, generated and used as normally in the rest of the system (generate pdf reports, view in portal, contribute to stats, etc.).
Additionally, add the option to convert an existing assessment to a video-only assessment so that corrected risk components can be manually entered in the even of sensor, data or operation problems that are otherwise invalidating a captured assessment.
This is intended to be solely a fallback option for situations where the sensor data is invalid for any reason, or sensors are not able to be used

# Detailed design
After capturing a video-only assessment, or converting an existing assessment to video-only, a slightly different “Extra input” screen will be presented.
An additional tab will be present on the “Extra information” modal called “Risk components” (or perhaps abbreviated to rx components, components, or similar). 
This tab will have an interface somewhat similar to the detailed data entry: All of the risk components (with degrees) contributing to the assessment would be listed with time input for repetitive or sustained periods.

For example:
## Repetitive & sustained
### Bend forward
```
20-45°------------------------------- [ ]minutes

45-90°------------------------------- [ ]minutes

 < 90°------------------------------- [ ]minutes
```

This manual entry will bypass the gray sensor data interpreters in the overview diagram below and feed directly into the red “Repetitive and sustained risk component blocks”. This means that all other operations of the system are consistent, it’s just that the source of the risk component blocks is a person observing instead of the sensors observing.


# Impacts
## Review risk assessment page
- An extra option in the NavBar context menu will need to be shown for sensor-assessments: “Convert to video-only”
- Video-only assessments will need to have full input restored
## Extra information modal
- The modal will need to display the “Risk components” tab for video-only assessments
## Database
- The database model for a riskAssessment will have an additional map field added:
manualRiskComponentsInputs: [DetectorIdentifier: [Degree: Exposure]]
## Drawbacks
Having a human observe the risk assessment, even when able to be looking at video, is not as consistent or objective as the sensors, and so this is a feature that should be relegated to a backup: to use when the sensors are not viable.
## Timeframe
Given that there is no new computing algorithms required, and this feature exists in a partial form already, less than 1 week of development and testing time is expected.

