A Wiki made for IT-Landscapes

# Docker

- Docker is an open-source platform that is made to simplify building, sharing and performing containers.
It allows applications and their dependencies to be isolated in lightweight, self-functioning environments known as Docker-containers.
These containers can then be used on nearly every system with Docker installed, regardless of the underlying infrastructure.

- Docker containers have to be created first before you can use them.
This can be done by the use of a dockerfile. This file contains instructions to build an image.
A Docker image can then be started. A started image is then known as a container.

- Images:
    - Docker-images are read-only templates with which Docker-containers can be made.
    - Docker-images form the base of Docker-containers.
    - Images contain the application code, runtime, libraries, dependencies and other configuration files that are needed to run an application.

- Containers:
    - Docker-containers are portable, executable units that are based on Docker-images.
    - Every container is isolated from other containers and contains all that is needed to run a specific application, including the runtime, files en resources.

- Dockerfile:
    - A Dockerfile is a text file that contains instructions for building a Docker image.
    - It contains all the steps needed to configure the environment, build the application, and create the image needed to run the application in a container.

_Example Dockerfile_
***

![Dockerfile - Docker - Visual Studio Code](https://github.com/user-attachments/assets/0a6ba731-3455-433d-bb56-4a0eda139c2f)
***
- Docker Hub:
    - Docker Hub is a service provided by Docker which is used for sharing and finding container images.
    - Docker Hub is also the place where you can change your Docker account settings, and where you can carry out administrative tasks by using the Docker Admin Console if you have or work for an organisation that uses Docker.

- Installation:
        - Docker has made manuals for [Mac](https://docs.docker.com/desktop/install/mac-install/), [Windows](https://docs.docker.com/desktop/install/windows-install/) and [Linux](https://docs.docker.com/desktop/install/linux-install/) in case you have problems with the installation process.
    - Download the Docker Desktop variant for your computertype [here](https://www.docker.com/products/docker-desktop/). It automatically detects your operating system.

![Docker](https://github.com/user-attachments/assets/67d490bc-fc86-496d-ad0e-2597efabad25)

    - Right clik on the downloaded installation file and "run as Administrator"
    - Click on OK to continue the installation

![Docker_wininstall1](https://github.com/user-attachments/assets/051e2300-2f15-4ec8-aa4a-e4e729010bd4)

    - Unpacking & Installation starts

![Docker_wininstall2](https://github.com/user-attachments/assets/2572b0b4-0ade-474d-a4f1-e9ef224ec71f)

    - Click on "Close and restart" to finish the installation

![Docker_wininstall3](https://github.com/user-attachments/assets/e10e4731-3689-4d7f-823d-74b5dc9781d7)

    - Docker is almost installed, and a desktop icon is created.
    - Start the docker application and complete the installation of "Docker Desktop" by clicking on Finish.

![Docker_wininstall4](https://github.com/user-attachments/assets/00289d38-bee3-4009-8b85-9db08e4b786c)

    - Type the following command in your terminal: docker run -dp 80:80 docker/getting-started

![Command Prompt](https://github.com/user-attachments/assets/85e1cca4-c9e9-4181-97b9-4d90d9edbd91)

    - Open your browser to http://localhost with the aforementioned port 80:80 like [this](http://localhost:8080/) (Note this only works when the container is running).

![Getting Started](https://github.com/user-attachments/assets/e49b235c-9099-4b64-ae60-290aadc82b5d)

- Basic Commands

    - docker run : to be able to open the file.
        - -d : To open the container in detached mode (In background).
        - -p 80:80 : Assigns port 80 of the host to port 80 of the container.
            `docker run -d -p 80:80 docker/getting-started`
        - Docker/getting-started : the image which is being used
        - (You can combine multiple flags such as -dp to shorten the entire command.)
            `docker run -dp 80:80 docker/getting-started`
    - docker build -t getting-started : This command uses the Dockerfile to create a new container image.
    - docker ps : to get the ID of the container.
    - docker stop : to stop the container.
    - docker rm : to remove the container.

- Docker Compose

    - Docker Compose is a tool that allows you to easily define and manage multi-container Docker applications using a YAML-configuration file.
Docker Compose allows you to specify your application's various services, network settings, volumes, and other configuration options,
making it easier to build and deploy complex application stacks.

    - Service: Represents a container that performs a specific task as part of your application.
This could for example be a web server, a database, or a cache service.

    - docker-compose.yml: Is a [YAML](https://en.wikipedia.org/wiki/YAML) configuration file that defines your application's services, network settings, volumes, and other configuration options.

_Example yml_
***
![Docker-compose yml - Docker - Visual Studio Code](https://github.com/user-attachments/assets/bc0ceae9-d664-4eb2-a46b-740ebd05b34d)
***
# CMS
- Why Wordpress
    - Wordpress was chosen because it has the highest number of people using it, so there is a lot of information online about it, making searching for sollutions for problems easier.
    - Wordpress is an open-source CMS with a lot of [themes](https://wordpress.org/themes/) and [plugins](https://wordpress.org/plugins/) available.
    - Harvard University, Microsoft, Nasa & thousands of others use Wordpress for their websites.
    - Wordpress is written in [PHP](https://en.wikipedia.org/wiki/PHP).

- Pull
    - Pull cms system of your choise (In this case wordpress) by typing this line in your command prompt.
    `docker pull wordpress`

![Wordpress](https://github.com/user-attachments/assets/83a02352-b6ca-4fec-b243-59cde48f340f)

# Databases
- Installing MongoDB
    - Download the MongoDB Community .msi installer from the following link: [MongoDB Download Center](https://www.mongodb.com/try/download/community?tck=docs_server)
    - In the Version dropdown, select the version of MongoDB to download (It automatically detects your operating system.)
    - In the Package dropdown, select msi.
    - Click Download.

![Download MongoDB Community Server _ MongoDB](https://github.com/user-attachments/assets/666299b0-2a78-4267-9173-1d88060acde4)

    - Run the MongoDB installer.
    - Go to the directory where you downloaded the MongoDB installer (.msi file). By default, this is your Downloads directory.
    - Double-click the .msi file.

    - Follow the MongoDB Community Edition installation wizard.
    - The wizard steps you through the installation of MongoDB and MongoDB Compass.

- Choose Setup Type
    - You can choose either the Complete (recommended for most users) or Custom setup type. The Complete setup option installs MongoDB and the MongoDB tools to the default location.
    - The Custom setup option allows you to specify which executables are installed and where.
    You can set up MongoDB as a Windows service during the install or just install the binaries.

- Databases
    - Databases are systems that store, modify, and access structured collections of information electronically.
    - Database Management Systems (DBMS) allow developers to communicate via code or a graphical user interface with a database.
    - Databases can store a wide range of data types, including text, numbers, dates and times, and files of various types.
- Relational Databases
    - Relational databases, a common database class, organize data into tables of rows and columns of information and rely on relationships to organize data.
    - A relational database schema is typically pre-defined before data is entered.
    - All relational databases use SQL to allow developers to communicate with the database using a common language.
    - Relational databases can be costly to set up and scale. Performance and cost are big factors in using a relational database in an application.
- Non-Relational Databases
    - Non-relational databases, another common database class, refers to any database that does not follow the relational model.
    - Non-relational databases typically have a more flexible schema and are more easily scaled than relational databases. However, the unstructured nature of the data can make it difficult to maintain, and each non-relational database has its own query language.

In the world of databases, there are many options for how our data can be stored.

- NoSQL stands for “not-only SQL” (also called “non-relational”, or “non-SQL”) and refers to any database that stores data in any format other than relational tables.
- NoSQL database technology grew in popularity due to datasets growing in size and complexity.
- NoSQL databases may provide flexibility, scalability, and speed advantages.
- NoSQL databases experience disadvantages such as lack of data integrity and lack of language standardization across different NoSQL databases.
- Common types of NoSQL databases include key-value, document, graph, and column-oriented.

- MongoDB is a NoSQL document database. This means that data entries in the database are stored inside documents within collections.
     - Choosing to use MongoDB has some key benefits:
     - Flexibility and Scalability
     - Developer Friendly
     - Diverse Cloud Tooling

- A MongoDB instance can contain many databases, and within a database there are collections of similar data. Collections contain individual records called documents that are stored as field-value pairs.
    
- JSON is a human-readable but inefficient format for storing data; conversely, BSON is not human-readable but is highly efficient.
    
- MongoDB users can easily store and manipulate data as JSON – even though internally, that data is stored as BSON.

- Data modeling is the practice of developing an organizational structure for the data in our database.
- Choosing a data model can have lasting implications on the database and its long-term performance, maintainability, and usability.
- Embedded documents and references are two of the most common ways to model data. These two methods help define the relationships between the data in collections.
- Reference-based data models are normalized; they use links inside of the data (typically via the `_id` field) to create relationships.
- Embedded data models are denormalized; they use nested documents inside of collections to create relationships.

![MongoDB](https://github.com/user-attachments/assets/3e672773-cbe8-4d45-b6c9-aa51ec555022)