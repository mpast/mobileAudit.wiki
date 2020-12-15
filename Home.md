This tool focus in three main parts: Static Analysis, Malware Analysis and Best Practices of Secure Android Coding.

## Static Analysis (SAST)

It will perform a full decompilation of the APK and extract all the possible information of it.

![Scan](https://miro.medium.com/max/434/1*p-s2Z9wKQ0D9Y3YxxbZeZQ.png)

It reports the different vulnerabilities and findings in the source code grouped by different categories.

![Findings](https://miro.medium.com/max/240/1*ovxMLMhMuBooXlvRYQzsLQ.png)

Also, it has full support on finding triage (change status and criticality)

![Triage](https://miro.medium.com/max/286/1*aLUxe6hC282yzSXTzqAg_A.png)

## Malware Analysis

It finds dangerous permissions and suspicious code.

![Malware Analysis](https://miro.medium.com/max/434/1*MUGxXmM8RDxNRyFhU5oFAg.png)

## Best Practices of Secure Android Coding

Tells the developers in which parts of the code they are coding securely and where they are not.

![Best Practices](https://miro.medium.com/max/434/1*z-FObW3iocnU654u9fZR9w.png)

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