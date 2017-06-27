### STARDOG BUILD SETUP 
To build KaBOB using the [Stardog](https://www.stardog.com/) triple-store you will need to obtain an Stardog license. The triple limit for the Stardog 'Community License' is too restrictive to build a KaBOB instance, however there is a free 30-day trial 'Developer License' which has no triple limit and is capable of serving a KaBOB instance.

Obtain your license key file (`stardog-license-key.bin`) and download `stardog-5.0.zip` after signing up for the Stardog 'Developer License', and place copies of both files in the `kabob.app.git/stardog/stardog_download` directory before proceeding.

   > At this point, the KaBOB build is ready to proceed via a succession of scripts that call Docker commands. All scripts should be run from the base directory of the project: `cd kabob.app.git`

### STARDOG BUILD STEP 1: Download data sources and generate RDF
The first step of the build downloads a collection of publicly available data sources and subsequently generates RDF versions of these sources that are grounded in classes defined in an [extension of the Information Artifact Ontology](https://github.com/UCDenver-ccp/ccp-extension-ontology). Optionally, the user can provide the local path to some data sources which are not directly downloadable (often due to licensing restrictions).

Run: `scripts/step1_rdf-gen.sh -k [KEY] -c [n] -d [DRUGBANK_XML_FILE] -p [PHARMGKB_RELATIONSHIPS_FILE]` 

where:
  * _[KEY]_ is a user-defined key to uniquely identify the KaBOB build. This key enables multiple KaBOB instances to be run in the same Docker environment. Example keys may be "development" or "production". **Keys must not contain whitespace or underscores.**
  * _[n]_ is the number of docker containers (1-5) that will be used to generate RDF. _n_ should be <= the number of cores available on your machine. _n_ new docker containers will be created to concurrently download and process the data source files required to build KaBOB. 
  * _[DRUGBANK_XML_FILE]_ is the path to the DrugBank `full database.xml` file on the local file system. The DrugBank `full database.xml` file can be downloaded from [here](https://www.drugbank.ca/releases/5-0-6/downloads/all-full-database) after creating an account and agreeing to the DrugBank license. **This argument is optional. If the user prefers to exclude DrugBank from the KaBOB build then this argument can be excluded. If you exclude this argument, also exclude the `-d` when calling scripts/step1_rdf-gen.sh.** 
  * _[PHARMGKB_RELATIONSHIPS_FILE]_ is the path to the PharmGKB `relationships.tsv` on the local file system. Use of this file requires a PharmGKB license which can be obtained [here](https://www.pharmgkb.org/licensing/). **Note: This argument is optional. If the user prefers to exclude the PharmGKB relationships from the KaBOB build then this argument can be excluded. If you exclude this argument, also exclude the `-p` when calling scripts/step1_rdf-gen.sh/**

   > This step may take >90 min depending on how many docker containers are used.
