pipeline {
 agent any
 stages {
 stage('Clone Repository') {
 steps {
 git 'https://github.com/aarshbh/Experiment_6.git'
 }
 }
 stage('Build') {
 steps {
 echo 'Building project...'
 }
 }
 stage('Prepare Deploy') {
 steps {
 sh '''
 mkdir -p deploy
 cp -r * deploy/
 '''
 }
 }
 stage('Deploy to GitHub Pages') {
 steps {
 withCredentials([usernamePassword(credentialsId: 'github-token', usernameVariable:
'USER', passwordVariable: 'TOKEN')]) {
 sh '''
 cd deploy
 git init
 git checkout -b gh-pages
 git add .
 git commit -m "Deploy"
 git remote add origin https://$USER:$TOKEN@github.com/username/cd-demo-app.git
 git push -f origin gh-pages
 '''
 }
 }
 }
 }
}