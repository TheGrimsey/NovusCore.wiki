## Preface
NovusCore is not production ready at the time of writing and much can & will change before it is. There are no guarantees that current data will work in future versions of the software.

***

## Part 1: Installation prerequisites.
 *Software required to build & run NovusCore.*

[CMake 3.12+](https://cmake.org/download/)

[OpenSSL 1.1+](https://www.openssl.org/source/)


### MySQL
[MySQL Server](https://dev.mysql.com/downloads/mysql/)

[MySQL Connector/C](https://dev.mysql.com/downloads/c-api/)

*Note: As of MySQL 8.0 the C api is integrated into MySQL directly and you only require MySQL Server*


**To build from source you will need a way to compile the code.** I recommend [Visual Studio Community Edition](https://visualstudio.microsoft.com/) on Windows but any IDE supported by CMake will work.

***

## Part 2: Cloning NovusCore repository.
NovusCore is divided into multiple submodules you will need to pull all of these to build the engine. You can either use a git GUI program like [Github Desktop](https://desktop.github.com/) or pull it manually via the command-line (You will need git installed for this)

To clone the repo and all submodules from the command-line use the following command:

`git clone --recurse-submodules https://github.com/novuscore/NovusCore.git`

**You can NOT use the download zip option on Github as it won't grab all submodules**