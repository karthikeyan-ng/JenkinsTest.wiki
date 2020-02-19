https://www.youtube.com/watch?v=BvUkXrAAqjE

General Tips
------------
How to start jenkins manually in Windows or Mac?
 - Open command prompt
 - Goto Jenkins directory
 - cmd>java -jar jenkins.war --httpPort=9090
 


Jenkins
-------
Admin User: admin
Admin Password: admin
http://localhost:8080/

1. HelloWorld Cmd
	Build Triggers
		CHECK Build periodically
				schedule: * * * * *
				
2. HelloWorld Build Remotely
	Build Triggers
		CHECK Trigger builds remotely (e.g., from scripts)
			Authentication Token: 12345
			
			Template: JENKINS_URL/job/HelloWorld%20Build%20Remotely/build?token=TOKEN_NAME
			Execute:  localhost:8080/job/HelloWorld%20Build%20Remotely/build?token=12345
			
3. How we can chain our Jenkins job execution?

	Lets assume:
		First Jenkins Job (3.1.HelloWorldBuild) is to build the job (java program)
		
		Second Jenkins Job (3.2.HelloWorldRun) is to execute the build output (run java program)
			Build Triggers
				CHECK Build after other projects are built
					Projects to watch (type) 3.1.HelloWorldBuild
					CHOOSE Trigger only if build is stable
			
		Third Jenkins Job (3.3.HelloWorldMessage) is to display the result (dispaly success result)
			Build Triggers
				CHECK Build after other projects are built
					Projects to watch (type) 3.2.HelloWorldRun
					CHOOSE Trigger only if build is stable
	
4. How we do Jenkins integration with Git and GitHub?

	Local Git
	---------
		- create a simple java class
		- create a git repository 
		- add new files
		- commit new files
		- push changes
	
	Jenkins
	-------
		- create a Freestyle project
		- Goto: Project Configure
			- Goto: Source Code Management
				SELECT Git
				Repositories
					Repository URL <Past your GIT repository.git>
					Credentials NONE
				Branches to build
					Branch Specifier (blank for 'any') by default "*/master"
					


	Extending Configuration:
		- Build Environment
			CHECK Delete workspace before build starts
			
			Explanation: Before build gets start execution it will delete the Jenkins C:\Program Files (x86)\Jenkins\workspace\4.TestRepo folder and do the fresh checkout from Git and exeucte build.
			
			Started by user Admin
			Building in workspace C:\Program Files (x86)\Jenkins\workspace\4.TestRepo
			[WS-CLEANUP] Deleting project workspace...
			[WS-CLEANUP] Deferred wipeout is used...
			[WS-CLEANUP] Done
			No credentials specified
		
		- Build Triggers
			CHECK Poll SCM
				Schedule * * * * *
	
			- Just add one new File to GitHub OR
			- Do some change in existing file
		
			Started by an SCM change
			Building in workspace C:\Program Files (x86)\Jenkins\workspace\4.TestRepo
			[WS-CLEANUP] Deleting project workspace...
			[WS-CLEANUP] Deferred wipeout is used...
			[WS-CLEANUP] Done
			No credentials specified
			Cloning the remote Git repository
			Cloning repository https://github.com/karthikeyan-ng/TestRepo.git

5. How to create users in Jenkins?

	In a team we have different users with different roles.
	
		Software Team can have 
			Team Lead (admin)
			Developer
			QA Guys
			Testers
			Dev Operations
			
	Manage Jenkins-> Manage Users-> Create User
	
		user1/1234 - User One
		user2/1234 - User Two
		user3/1234 - User Three
			
	Logout from Admin
	
	Login with user1 user
		Click on the "User One" and click configure
		
6. How to suppress/restrict some of the Jenkins functionality which is not required for other users.

	- Lets assume user1 and user2 are not an admin users. Hence, they should not have rights to do any change in Jenkins primary configurations.
	- For this, we have to install some plugins in jenkins for Role
		Manage Jenkins -> Manage Plugins --> Available 
			Role-based Authorization Strategy
			
	- Manage Jenkins -> Configure Global Security
		1. CHECK Enable security
			Authorization -> Role-Based Strategy  
		
		Apply -> Save
		
	- Manage Jenkins -> Manage and Assign Roles
		Manage Roles
			Global Roles
				-> Role to add	"employee"
				-> select what ever role you want to assign it to employee
			
			Project Roles
				-> Role to add	 "java-developer"
				-> Role to add	 "intern"
				-> Role to add	 "tester"
				-> Pattern "<name>"
					- this name will be part of job/node
	
		Assign Roles
		
			Global roles

				User/group to add ==> add user1, user2, user3
			
				CHECK user1, user2, user3 are part of employee
				
			Item roles
				
				User/group to add ==> add user1, user2, user3
				
				user1 = java-developer
				user2 = intern
				user3 = tester
				
7. How to do some of Jenkins configuration using configure system in Manage Jenkins?

	Manage Jenkins -> Configure System
	
	System Message: 
		(By default this message display in plain text format)
		If you want to include HTML tags inside this message, do the followings.
		
		Manage Jenkins -> Configure Global Security -> Markup Formatter -> Safe HTML
		
	# of executors	
		Number of jobs to be executed in Jenkins parallelly
		
	Quiet period
		default wait period for jobs to kick start.
			
			
	etc...
	
8. How we can build or test simple Maven project using Jenkins?

	- create a simple maven project
	- add all files to git
	- commit files
	- push files to GitHub
	
	In Jenkins
	----------
	- create a job using "Freestyle Project"
	- Geneal:
		GitHubProject:
			Project url: https://github.com/karthikeyan-ng/JenkinsTest/
			
		Source Code Management
			Git -> Repositories -> Repository Url: https://github.com/karthikeyan-ng/JenkinsTest.git
			Branches to build -> */master
				
		Build Triggers
			GitHub hook trigger for GITScm polling
			
		Build Environment
			Delete workspace before build starts
			
		Build:
			Goals: clean test
			
	- Plugin: Maven Integration (check is this required)
	
	WHAT WOULD HAPPEN IF THE GIVEN MAVEN GOAL IS NOT AVAILABLE?
		- Maven would throw an error and Jenkins marked job as failure
		
9. How you can send email notification using Jenkins?

	https://domar.com/smtp_pop3_server
	
	Manage Jenkins -> Configure System
	
		Extended E-mail Notification - is a plug in which will be installed at the very initial stage of Jenkins
			
	
		E-mail Notification (Default)
			
			SMTP Server: smtp.gmail.com
			Default user e-mail suffix: @gmail.com
			User Name (From): karthikeyan.ng.jobs@gmail.com
			Password: your email password
			Use SSL: YES
			SMTP Port: 465
			Test configuration by sending test e-mail: YES
			Test e-mail recipient (TO): karthikeyan.ng@gmail.com
			
			TIP: If you are facing any issues regarding email security error,
			Goto: your From gmail account settings
				https://myaccount.google.com
				
			Search: Less secure app access -> Turn ON
			
	GOTO: Your Jenkins Job
		- Post-build Actions -> Add Post Build Actions -> E-Mail Notification -> Recipients
		- Send e-mail for every unstable build YES
		
10. Jenkins Pipeline and How to use pipelines in Jenkins using Pipeline Script?

	Ref: https://jenkins.io/doc/book/pipeline/
	Two type of pipeline
		1. Declarative
		2. Scripted
		
	- Create a Jenkins job called "PipelineDemo" using Pipeline
	
	General
		GitHub Program
			Project Url -> https://github.com/karthikeyan-ng/JenkinsTest
	
	Pipeline
		Definition -> Pipeline Script
			
			https://jenkins.io/doc/book/pipeline/#declarative-pipeline-fundamentals
			
			bat -> will be replaced by "sh" on linux
			
			pipeline {
				agent any 
				stages {
					stage('clone-repo and clean') { 
						steps {
							bat "git clone https://github.com/karthikeyan-ng/JenkinsTest.git"
							bat "mvn clean -f JenkinsTest"
						}
					}
					stage('Test') { 
						steps {
							bat "mvn test -f JenkinsTest" 
						}
					}
					stage('Deploy') { 
						steps {
							bat "mvn package -f JenkinsTest"  
						}
					}
				}
			}

	Try: Build #1 -> It will run and complete successfully
		 Build #2 -> This time you will face some error, as shown below
			C:\Program Files (x86)\Jenkins\workspace\PipelineDemo>git clone https://github.com/karthikeyan-ng/JenkinsTest.git 
fatal: destination path 'JenkinsTest' already exists and is not an empty directory.

			FIX: Before do the Git clone activity, delete the JenkinsTest
			
				stage('clone-repo and clean') { 
					steps {
						bat "rd /s /q JenkinsTest"
						bat "git clone https://github.com/karthikeyan-ng/JenkinsTest.git"
						bat "mvn clean -f JenkinsTest"
					}
				}
			
11. Jenkins Pipeline and How to use pipelines in Jenkins using SCM Jenkins file?

	- Create a Jenkins job called "PipelineDemo" using Pipeline
	
	General
		GitHub Program
			Project Url -> https://github.com/karthikeyan-ng/JenkinsTest
	
	Pipeline
		Definition -> Pipeline Script from SCM
		SCM -> Git
		Repositories
			Repository URL: https://github.com/karthikeyan-ng/JenkinsTest.git
		Script path -> Jenkinsfile
		Lightweight checkout -> YES
		
12. How we can create the slave nodes in Jenkins? and
	What is the master and slave node?
	
	Master Node: Where ever your Jenkins is running it's your master node
	
	Scenario: Suppose a particular Jenkins job is such a heavy and your Jenkins master does not have such capability to execute such a large volumn of job, then we can extend this to slave node.
	
	How to create a slave node in Jenkins?
	
		Step1:
			Jenkins -> Manage Jenkins -> Manage Nodes
			
			New Node ->
				Node name -> ubuntu_164_agent
			CHECK Permanent Agent
			
			Click OK
			
			# of executors -> i.e number of parallel jobs which can be executed on slave node
	
	
		Step2:
			Jenkins -> New Item -> TestSlave1 -> Freestyle Project -> OK
			
			General -> 
				CHECK Restrict where this project can be run
				Label Expression: ubuntu_164_agent
				
			Build -> Execute Windows batch command
			Command: echo "This message is executed on slave node"
		
		Step3:
			Build this job. 
			
13. How we can create a slave agent and launch this slave agent via the method called java web start?

	Jenkins -> Manage Jenkins -> Configure System -> 
		Jenkins Location -> Jenkins URL ->
			http://localhost:8080/ ==> http://192.168.56.1:8080/
			
	Jenkins -> Manage Jenkins -> Manage Nodes ->
		New Node ->
				Node name -> windows_8_agent
			CHECK Permanent Agent
			
			Click OK
			
			Launch method -> Launch agent via Java Web Start (If you are not able to see this entry then apply below FIX and then continue)
	
	FIX:
		Jenkins -> Manage Jenkins -> Configure Global Security -> Agents
			-> TCP port for JNLP agents	
					Change from "Disable" to "Random" (port)
		
	
	-> Download the agent.jar to the configured path M:\3
	-> Open command prompt and execute this command
		java -jar agent.jar -jnlpUrl http://192.168.56.1:8080/computer/windows_8_agent/slave-agent.jnlp -secret e2c506c93fcc09bc77781e8685f19d1cba172256a188b449b4c0cda9f768f724 -workDir "M:\3"
		
	-> Go to your Jenkins portal and Verify your windows node is up and running
	
	
	Now, create a job which we going to execute on windows_8_agent slave
		-> New Job -> WindowsTest1 -> Freestyle Project -> OK
		-> General -> 
			CHECK Restrict where this project can be run
			Label Expression: windows_8_agent
			
		-> Run the build
		
14. How we can parameterized your build in Jenkins?

	- For sometimes, your build requires to take one or more inputs as parameters.
	- Jenkins provids a option to give inputs as parameters before building your job.
	
	-> New Job -> Parameterized -> Freestyle Project -> OK
		
		-> General -> 
			CHECK This project is parameterized
			
			Select -> String Parameter
			Name: platform
			Default Value: Windows
			CHECK Trim the string
			
		-> Build -> Execute Windows batch command
			Command: 
				echo $platform
	
		-> Execute this job by clicking "Build with Parameters"
		

15. How to use Jenkins CLI?

	Jenkins -> Manage Jenkins -> Jenkins CLI
	

16. How we can create a multi branch Jenkins pipeline project?

	Scenario: Suppose a developer works on certain "feature-1" on Git branch. GitHub repository contains 2 branches.
		1. Master
		2. Feature-1
	
	How the developer would test his/her implemented feature-1 with master branch using multi branch Jenkins pipeline?
	
	-> New Job -> MultiPipeLineProject -> Multibranch Pipeline -> OK
	
		-> Branch Sources -> Git
			Project Repository -> https://github.com/karthikeyan-ng/JenkinsTest.git
		
		-> Scan Multibranch Pipeline Triggers
			CHECK Periodically if not otherwise run
				Interval 2 minutes
				
	Git:
		- Create a feature-1 branch from your master branch
			git branch feature-1
		
		- push feature-1
			git push origin feature-1
		
	After this, you can see that your Jenkins MultiPipeLineProject will build feature-1 
	project.

17. How to configure SonarQube in Jenkins?

	Prerequisit check in your Jenkins:
		Jenkins -> Manage Jenkins -> Global Tool Configuration
			Git -> Git installations -> Path to Git executables -> should configured properly
			
		Jenkins -> Manage Jenkins -> Configure System -> E-mail Notification
		
		
	-> New Job -> SonarTest -> Freestyle project -> OK
			
	-> Goto SonarTest -> Configure -> General 
		-> GitHub project 
			-> Project url -> https://github.com/karthikeyan-ng/LearnJava8.git
	
		-> Source code Management
			-> Git -> Recipients -> Repository URL -> https://github.com/karthikeyan-ng/LearnJava8.git
		
		
	In order to execute the above said job, download / install 
		1. Maven
			- goto Maven folder E:\JAVA\Maven\apache-maven-3.6.0\conf
			- open settings.xml
				goto pluginGroups -> added <pluginGroup>org.sonarsource.scanner.maven</pluginGroup>
				goto profiles ->
					<profile>
						<id>sonar</id>
						<activation>
							<activeByDefault>true</activeByDefault>
						</activation>
						<properties>
							<!-- Optional URL to server. Default value is http://localhost:9000 -->
							<sonar.host.url>
								http://localhost:9000
							</sonar.host.url>
						</properties>
					<profile>
		
		2. SonarQube
			- goto local computer sonar path E:\JAVA\SonarQube\sonarqube-6.7.6\bin\windows-x86-64
			- open the above path in command prompt
			- execute StartSonar.bat
			
		3. Open your maven project
	`	
	-> Build -> Execute Windows batch command -> command -> mvn clean sonar:sonar
	-> See the sonar report by using http://localhost:9000/dashboard/index/com.techstack:simple-project
	
18. How to deploy application to PCF environment using Jenkins?
	
	Prerequisit: Install Jenkins Plugin:
		https://wiki.jenkins.io/display/JENKINS/Deploy+Plugin
		https://plugins.jenkins.io/cloudfoundry
	
	Manage Jenkins -> Manage Plugins -> Available -> cloudfoundrycloudfoundry -> install
	
	Create a Job:
	1. New Item -> Maven Project -> PCFDeployment
		General:
			GitHub project -> 	Project url-> https://github.com/karthikeyan-ng/DeployToPcf
		
		Source Code Management:
			Git -> Repositories -> Repository URL -> https://github.com/karthikeyan-ng/DeployToPcf.git

		Build Triggers:
			Build whenever a SNAPSHOT dependency is built
			
		Build Environment:
			CHECK Delete workspace before build starts
			
		Build:
			Maven Version:
			Root POM: /hello-service/pom.xml
			Goals and options: clean build package
			
		Post-build Actions:
			SELECT Push to Cloud Foundry
			
			Target: https://console.run.pivotal.io/
			Credentials: -- Add / Select --
			Username: karthikeyan.ng@gmail.com
			Password:
			
	
	
cd M:\2\
M:
set path=C:\Program Files\Java\jdk1.8.0_152\bin
javac HelloWorld.java
java HelloWorld
