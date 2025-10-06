# Project Instructions

## Downloading JAR Files

To download the required JAR files and place them in the `./jars` directory, follow these steps:

### Using PowerShell (Windows)
1. Save the following script as `download_jars.ps1`:
   ```powershell
   # Create jars directory if it doesn't exist
   New-Item -ItemType Directory -Force -Path "./jars"

   # Download the JAR files
   Invoke-WebRequest -Uri "https://repo1.maven.org/maven2/com/amazonaws/aws-java-sdk-bundle/1.12.767/aws-java-sdk-bundle-1.12.767.jar" -OutFile "./jars/aws-java-sdk-bundle-1.12.767.jar"
   Invoke-WebRequest -Uri "https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-aws/3.3.4/hadoop-aws-3.3.4.jar" -OutFile "./jars/hadoop-aws-3.3.4.jar"
   Invoke-WebRequest -Uri "https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-common/3.3.4/hadoop-common-3.3.4.jar" -OutFile "./jars/hadoop-common-3.3.4.jar"
   Invoke-WebRequest -Uri "https://repo1.maven.org/maven2/org/postgresql/postgresql/42.7.8/postgresql-42.7.8.jar" -OutFile "./jars/postgresql-42.7.8.jar"
   ```
2. Open PowerShell, navigate to the script's directory (e.g., `cd C:\Path\To\Directory`), and run:
   ```
   .\download_jars.ps1
   ```
3. If prompted, allow script execution by setting the execution policy:
   ```
   Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
   ```

### Using Shell Script (Linux/Mac/WSL)
1. Save the following script as `download_jars.sh`:
   ```bash
   #!/bin/bash

   # Create jars directory if it doesn't exist
   mkdir -p ./jars

   # Download the JAR files
   wget -P ./jars https://repo1.maven.org/maven2/com/amazonaws/aws-java-sdk-bundle/1.12.767/aws-java-sdk-bundle-1.12.767.jar
   wget -P ./jars https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-aws/3.3.4/hadoop-aws-3.3.4.jar
   wget -P ./jars https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-common/3.3.4/hadoop-common-3.3.4.jar
   wget -P ./jars https://repo1.maven.org/maven2/org/postgresql/postgresql/42.7.8/postgresql-42.7.8.jar
   ```
2. Make the script executable:
   ```
   chmod +x download_jars.sh
   ```
3. Run the script:
   ```
   ./download_jars.sh
   ```
4. Ensure `wget` is installed (install with `sudo apt install wget` if needed).

### Verification
After running the script, check the `./jars` directory to confirm all JAR files are downloaded:
- `aws-java-sdk-bundle-1.12.767.jar`
- `hadoop-aws-3.3.4.jar`
- `hadoop-common-3.3.4.jar`
- `postgresql-42.7.8.jar`