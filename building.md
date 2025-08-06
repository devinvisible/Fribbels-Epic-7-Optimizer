# Building the app (node + electron)

- Using at least nvm 20.18.1
  ```
  nvm install 20.18.1
  nvm use 20.18.1
  ```

- Using yarn instead of npm
  ```
  npm install -g yarn
  yarn install
  yarn start
  ```

# Building the backend (java)

- Using JDK 8
  - https://adoptium.net/en-GB/temurin/releases/?version=8&os=any&arch=any
  - https://adoptium.net/en-GB/download?link=https%3A%2F%2Fgithub.com%2Fadoptium%2Ftemurin8-binaries%2Freleases%2Fdownload%2Fjdk8u462-b08%2FOpenJDK8U-jdk_x64_windows_hotspot_8u462b08.msi&vendor=Adoptium
    ```
    C:\> java -version
    openjdk version "1.8.0_462"
    OpenJDK Runtime Environment (Temurin)(build 1.8.0_462-b08)
    OpenJDK 64-Bit Server VM (Temurin)(build 25.462-b08, mixed mode)
    ```

- Using maven
  - https://maven.apache.org/download.cgi
  - Extract to some directory
  - Create `MAVEN_HOME` env var to that directory
  - Add that directory `\bin` to the path
  - Check the `mvn -v` works
    ```
    cd backend
    mvn clean install
    ```

- Backup `data\jar\backend.jar` if you want
- `copy backend\target\backend-1.0.jar data\jar\backend.jar`

# Running thee app
- `yarn start`
- Or for debugging:
  ```
  yarn build-dll
  set DEBUG_PROD=true yarn start-main-debug
  ```