pipeline{
   agent any 
   
       stages{
    
         stage('Clean'){
              steps{
                 sh'gradle clean'
                  }
         }
         stage('Compile'){
              steps{
                 sh'gradle compileJava'
                  }
         }
         stage('Test'){
              steps{
                 sh'gradle test'
                  }
         }
         stage('Build'){
              steps{
                 sh'gradle build'
                  }
         }
         stage('Run'){
              steps{
                 sh'gradle run'
                  }
         }
      }
    }
         
     
