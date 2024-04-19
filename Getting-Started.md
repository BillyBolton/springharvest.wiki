This project strives to ensure all dependencies use the most current up-to-date LTS versions.

| Name           	| Version         	| Documentation                              	| Instructions                                                                                                                                                                                                                                                                                                                         	|
|----------------	|-----------------	|--------------------------------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Docker Desktop 	| 4.25.2 (129061) 	| https://docs.docker.com                    	| This project uses [Liquibase](https://www.liquibase.com) to track the database changelogs used in the examples submodules, while populating test data for automated and manual testing. As such, please ensure Docker is running in the background by opening Docker Desktop. You may notice Liquibase fails at start up, otherwise. 	|
| Java           	| 21.+            	| https://docs.oracle.com/en/java/javase/21/ 	| Ensure Java with the specified version is sourced by configuring your preferred IDE and/or manually in your computer settings.                                                                                                                                                                                                       	|

## IDE Configuration

<details><summary>
JetBrains IntelliJ
</summary>
<h3>Configuring Annotation Processing</h3>
Please follow the documentation for <a href=https://www.jetbrains.com/help/idea/annotation-processors-support.html#-rsvyic_13>Configuring an annotation profile</a> in IntelliJ, ensuring that the <code>Enable annotation processing</code> setting is enabled.
</details>

<details>
<summary>
Eclipse
</summary>
Please follow the documentation for Eclipse JDT-APT Project <a href=https://eclipse.dev/jdt/apt/index.php>here</a>.
</details>

<details>
<summary>
VSCode
</summary>
Please follow the documentation for <a href=https://devblogs.microsoft.com/java/java-on-visual-studio-code-update-december-2022/#annotation-processing-support-in-gradle>Annotation processing support in Gradle</a> for VSCode.
</details>

## Secrets

The root directory has a file called `secrets-TEMPLATE.gradle` that stores they key-value that Gradle will use to source private dependencies and running CI/CD processes like Sonar Cloud scanning.

### Using Secrets Locally

To populate these secrets:

1. Duplicate the `secrets-TEMPLATE.gradle` file and rename it to `secrets.gradle`. (The `secrets.gradle` file is included in `.gitignore`.)

2. Replace all respective values. You may reference secret configuration for the respective services below.

<details>
<summary>
Github
</summary>

Complete the steps for <a href=https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic>"Creating a personal access token (classic)"</a>, ensuring that it has <code>read packages</code> permission selected.

<table>
<tr>
<th>Key</th>
<th>Example Value</th>
<th>Description</th>
</tr>

<tr>
<td>GPR_USER</td>
<td><code>"Jane Doe"</code></td>
<td>Github Username</td>
</tr>

<tr>
<td>GPR_KEY</td>
<td><code>"ghp_xXxxxXXXxXxxxxXxXXXXxxxxXxXxXXXxXxXX"</code></td>
<td>Github Access Token</td>
</tr>

</table>

</details>

<details>
<summary>
Sonar
</summary>

Forking this project will not fork other CI/CD processes that use third-party tools & services, like Sonar Cloud. Contributors are free to use whichever tooling they'd like in their forked repository. As such, explaining steps to replicate the GitHub Actions in this repository to work in your own forked repository is out-of-scope for this document. If you would like to use Sonar Cloud locally, however, please reference the Sonar Cloud setup documentation <a href=https://github.com/SonarSource/sonarcloud-github-action>here</a> and populate the secrets below in your <code>secrets.gradle</code> file.

<table>
<tr>
<th>Key</th>
<th>Example Value</th>
<th>Description</th>
</tr>

<tr>
<td>SONAR_ORGANIZATION</td>
<td><code>"MyOrganization"</code></td>
<td>Your GitHub organization or username.</td>
</tr>

<tr>
<td>SONAR_PROJECT_KEY</td>
<td><code>"MyOrganization_springharvest"</code></td>
<td>Your organization's Sonar Cloud project name.</td>
</tr>

<tr>
<td>SONAR_TOKEN</td>
<td><code>"ghp_xXxxxXXXxXxxxxXxXXXXxxxxXxXxXXXxXxXX"</code></td>
<td>Your secure Sonar Cloud token that is associated with your personal or organization configured Sonar project.</td>
</tr>

</table>

</details>

# Development Tools (Optional)

| Name              	| Documentation                                    	| About                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      	|
|-------------------	|--------------------------------------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| DBeaver Community 	| https://dbeaver.io/                              	| DBeaver Community is a free cross-platform database tool for developers, database administrators, analysts, and everyone working with data. It supports all popular SQL databases like MySQL, MariaDB, PostgreSQL, SQLite, Apache Family, and more.                                                                                                                                                                                                                                                                                        	|
| Docker            	| https://www.docker.com/community/open-source/    	| Docker collaborates with the open source ecosystem through an array of projects that continue to fuel the containerization movement, the Docker platform and other Docker products.                                                                                                                                                                                                                                                                                                                                                        	|
| Postman           	| https://www.postman.com/product/what-is-postman/ 	| Postman is an API platform for building and using APIs. Postman simplifies each step of the API lifecycle and streamlines collaboration so you can create better APIs—faster.                                                                                                                                                                                                                                                                                                                                                              	|
| SDKMAN            	| https://sdkman.io/                               	| Meet SDKMAN! – your reliable companion for effortlessly managing multiple Software Development Kits on Unix systems. Imagine having different versions of SDKs and needing an stress-free way to switch between them. SDKMAN! steps in with its easy-to-use Command Line Interface (CLI) and API. Formerly known as GVM, the Groovy enVironment Manager, SDKMAN! draws inspiration from familiar tools like apt, pip, RVM, and rbenv and even Git. Think of it as your helpful toolkit friend, ready to streamline SDK management for you. 	|