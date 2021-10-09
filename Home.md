Mobile Audit tries to find vulnerabilities in the first steps of the development lifecycle, so it focuses alone in static analysis and it does not require the applications to have a runtime environment.

This tool focus in three main parts: Static Analysis, Malware Analysis and Best Practices of Secure Android Coding.

## Static Analysis (SAST)

It will perform a full decompilation of the APK and extract all the possible information of it.

![Scan](https://miro.medium.com/max/1400/0*Tq-RqLxGGJ4Sl6UF.png)

It reports the different vulnerabilities and findings in the source code grouped by different categories.

![Findings](https://miro.medium.com/max/1400/1*zq9pnLsyL4KqGs2GYZ1CMg.png)

Also, it has full support on finding triage (change status and criticality)

![Triage](https://miro.medium.com/max/1400/1*T_8dQXG80PBfpIIqaWgQaA.png)

## Malware Analysis

It finds dangerous permissions and suspicious code.

![Malware Analysis](https://miro.medium.com/max/434/1*MUGxXmM8RDxNRyFhU5oFAg.png)

## Best Practices of Secure Android Coding

Tells the developers in which parts of the code they are coding securely and where they are not.

![Best Practices](https://miro.medium.com/max/1400/1*0Xgb-J8g2QUaKPSQzvrzlw.png)

## Tool integrations

### Virus Total (API v3)
It checks if there has been an scan of the APK and extract all its information. Also, there is the possibility of uploading the APK is selected a property in the environment.

![VirusTotal](https://miro.medium.com/max/434/1*uln_FxA1A6hytHxVlVfZ1w.png)

Once the analysis it is performed, there will appear all the information of the different detections:

![Detections](https://miro.medium.com/max/434/1*5Aq3TtmgEOBYcTUvJuM97w.png)

### Defect Dojo (API v2)
It is possible to upload the findings to the defect manager

![DefectDojo](https://miro.medium.com/max/434/1*udPEc9xViNOtmo4rtUAt3Q.png)

### MalwareDB
It checks in the database if there are URLs in the APK that are related with Malware.

![MalwareDB](https://miro.medium.com/max/434/1*y1PRxO_GHkv-poef4oCFKQ.png)