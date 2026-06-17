pipeline{
	agent any
	
	tools{
		gradle 'Gradle'
	}
	
	stages{
		stage('Checkout'){
		
		steps{
			git branch :'master',url:''
		}
	  }
	  
	  	stage('Build'){
		
		steps{
			sh 'gradle build'
		}
	  }
	  	stage('Test'){
		
		steps{
			sh 'gradle test'
		}
	  }
	  stage('Run Application'){
		
		steps{
			sh 'gradle run'
		}
	  }
	 }
	 post{
	 	success{
	 	
	 	
	 		echo 'build'
	 	}
	 	
	 	failure{
	 	     
	 	     echo 'fail'
	 	    }
	 	}
	 }
	 
