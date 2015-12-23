TortoiseSVN is a Windows subversion client.

* Download and run [TortoiseSVN installer](http://tortoisesvn.net/downloads.html).
* Select **Next**
* Select **I accept the terms in the License Agreement**.
* Select **Next**.
* Select **command line client tools** then select **Will be installed on local drive**.
* Select **Next**.

![](images/Install-TortoiseSVN_01.png)

* Select **Install**.

# Verify Install #

To ensure proper installation of command line client tools, open a *Command Window* by pressing *Windows + R*, typing `cmd` and selecting **OK**, then enter the following command:

```
svn --version
```

Ensure that you see output similar to this:

![](images/Install-TortoiseSVN_02.png)