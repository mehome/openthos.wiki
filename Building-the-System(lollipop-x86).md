<link href="http://kevinburke.bitbucket.org/markdowncss/markdown.css" rel="stylesheet"></link>
# Building the System

The following instructions to build the **LOLLIPOP-X86 SOURCE CODE**. The basic sequence of build commands is as follows:

## Set up environment

nitialize the environment with the envsetup.sh script. Note that replacing source with . (a single dot) saves a few characters, and the short form is more commonly used in documentation.

 ```
source build/envsetup.sh
 ```

or

 ```
. build/envsetup.sh
 ```

## Choose a Target

Choose which target to build with lunch. The exact configuration can be passed as an argument. For example, the following command: