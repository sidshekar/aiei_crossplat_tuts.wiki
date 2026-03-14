Welcome to the aiei_crossplat_tuts wiki!

# 1. Get Access Token from Github
      In github click your avatar-> Go to settings-> Developer Settings (at the bottom) -> 
      Personal Access Tokens -> Tokens (Classic) -> 
      Generate New Token -> Generate New Token (Classic) -> 
      Set Note (Give small description) -> set Expiration (as needed could select No Expiration) -> 
      select all tick boxes (not all are required, but to be safe just select all) -> Click Generate Token -> 
      Copy the token generated it will be required in Jenkins. 


# 2. Set Credentials in Jenkins
      In Jenkins go to Settings (Gear) ->Credentials-> Add Credentials-> 

      Set Username - this is your git user name
      password - paste the access token you generated here
      id - Give an id (remember this id as it will be needed in the jenkins script)
      Click Save

<img width="1300" height="633" alt="image" src="https://github.com/user-attachments/assets/8f40fcf3-f5db-4cad-851a-51f8964e745a" />

# 3 .Jenkins Build Script

<img width="1147" height="616" alt="image" src="https://github.com/user-attachments/assets/8e75a83f-d535-441d-a32c-d7f6e4aefe53" />


     //Jenkins Script

     pipeline { agent any

     // Set Environment variables
     environment {
        UAT_PATH      = "C:\\Program Files\\Epic Games\\UE_5.4\\Engine\\Build\\BatchFiles\\RunUAT.bat"
        ENGINE_EDITOR_PATH = "C:\\EpicGames\\UE_5.4\\Engine\\Binaries\\Win64\\UnrealEditor-Cmd.exe"
        PROJECT_PATH  = "${WORKSPACE}\\jenkinsTestFPS.uproject"
        BUILD_OUTPUT  = "${WORKSPACE}\\builds\\jenkinsTestFPS"
     }

     // Stages go under Stages
     stages {

        // initialize stage
        stage('Initialize Build Tag') { 
            steps { 
                script { 
                        def timestamp = new Date().format('yyyyMMdd_HHmm') 
                        env.BUILD_TAG = "${env.BUILD_NUMBER}_${timestamp}" 
                        echo "Build tag set to: ${env.BUILD_TAG}" 
                } 
            } 
        }

        // Checkout from repo stage
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM',
                    branches: [[name: '*/master']], // could be main or master, so check
                    userRemoteConfigs: [[url: 'https://github.com/sidshekar/aiei_crossplat_tuts', // url to git repo location
                    credentialsId: 'sidshekar-jenkins-test']], //id you set under jenkins credentials
                    extensions: [
                        [$class: 'CloneOption', timeout: 120, shallow: true, depth: 1, noTags: false, honorRefspec: true],
                        [$class: 'CheckoutOption', timeout: 120],
                        [$class: 'GitLFSPull']
                    ]
                ])
            }
        }

        // Windows build stage
        stage('Build') {
        steps {
            echo "Compiling C++ source code..."
            bat """
            call "%UAT_PATH%" BuildCookRun ^
             -project="%PROJECT_PATH%" ^
             -noP4 ^
             -platform=Win64 ^
             -clientconfig=Development ^
             -build ^
             -cook ^
             -stage ^
             -pak ^
             -archive ^
             -archivedirectory="%BUILD_OUTPUT%\\WindowsBuild_${env.BUILD_TAG}" ^
             -cookdir=/Game ^
             -unversionedcookedcontent ^
             -clean ^
             -NoXGE ^
             -IgnoreCookErrors ^
             -CrashReporter
            """
         }
     }

     // zipping the build stage
     stage('Zip Windows Build') {
            steps {
                bat """
                powershell -Command "Compress-Archive -Path '%BUILD_OUTPUT%\\WindowsBuild_${env.BUILD_TAG}\\*' -DestinationPath '%WORKSPACE%\\WindowsBuild_${env.BUILD_TAG}.zip' -Force"
                """
            }
        }


      }// stages end bracket

      post {
      success {
        echo "Unreal Engine build completed successfully!"

        echo "Archiving artifacts..."

        archiveArtifacts artifacts: "WindowsBuild_${env.BUILD_TAG}.zip", allowEmptyArchive: true

        echo "Build artifacts available at:"
        echo "${env.BUILD_URL}artifact/"

       }
       failure {
        echo "Build failed. Check the logs under the Jenkins console output."
        }
      }



      } // pipeline end


# 4. Output - On Jenkins server PC this is what happens in Program Data folder 

<img width="895" height="526" alt="image" src="https://github.com/user-attachments/assets/f122a399-c139-4e9c-bf42-6587e512bd1c" />


<img width="996" height="221" alt="image" src="https://github.com/user-attachments/assets/64e30788-82b6-4bd2-a0ae-2e1c834fb2db" />

#5. Jenkins Pipeline Output

<img width="867" height="566" alt="image" src="https://github.com/user-attachments/assets/910d5188-796b-43da-907a-bf0e4509b9d0" />

