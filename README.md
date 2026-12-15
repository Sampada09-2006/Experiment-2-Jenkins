pipeline {
agent any
stages {
stage('Clone') {
steps {
git branch: 'main',
url: 'https://github.com/Sampada09-2006/Experiment-2-Jenkins.git'
}
}
stage('Build') {
steps {
echo 'Build completed successfully'
￼
}
}
stage('Test') {
steps {
echo 'Test stage completed successfully'
}
}
}
}
