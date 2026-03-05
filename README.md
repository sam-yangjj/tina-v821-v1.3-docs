# Tina Linux SDK for V821 Series - Version V1.2

Tina Linux is an embedded software system developed by Allwinner Technology based on the Linux kernel, specifically designed for smart hardware products.

Tina Linux v5.0 includes boot source code, kernel source code, MCU source code, drivers, tools, system middleware, and application packages used in Linux system development. It allows for easy customization, compilation, and packaging to generate Linux firmware images.

## Note

In SDK 1.2, the default debugging baud rate has been changed from 115200 to 1500000. Please use 1500000 to connect to the debug serial port.

## Documents

Please go to the 'docs' folder to view the complete SDK documentation. For the latest documentation, please visit http://open.allwinnertech.com/.

## Get started

### Set up environment

Take Ubuntu 22.04 as an example:

```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y build-essential python3 python3-dev subversion git libncurses5-dev zlib1g-dev gawk flex bison quilt libssl-dev xsltproc libxml-parser-perl mercurial bzr ecj cvs unzip lsof tree python-is-python3
sudo apt-get install -y kconfig-frontends android-tools-mkbootimg python2 libpython3-dev

sudo dpkg --add-architecture i386
sudo apt-get update

sudo apt-get install -y gcc-multilib
sudo apt-get install -y libc6:i386 libstdc++6:i386 lib32z1
```

### Compile SDK

```
(1) source build/envsetup.sh  # Get Tina environment variables
(2) lunch                     # Load the plan list, select the plan
(3) mp                        # Compile and pack
```

Finally, if the compilation is completed, the following output will be displayed, indicating that the compilation and packaging are finished. The packaged firmware can be found in the 'out' directory.

## License

```
Copyright (c) 2019-2025 Allwinner Technology Co., Ltd. ALL rights reserved.

Allwinner is a trademark of Allwinner Technology Co.,Ltd., registered in
the the People's Republic of China and other countries.
All Allwinner Technology Co.,Ltd. trademarks are used with permission.

DISCLAIMER
THIRD PARTY LICENCES MAY BE REQUIRED TO IMPLEMENT THE SOLUTION/PRODUCT.
IF YOU NEED TO INTEGRATE THIRD PARTY'S TECHNOLOGY (SONY, DTS, DOLBY, AVS OR MPEGLA, ETC.)
IN ALLWINNERS'SDK OR PRODUCTS, YOU SHALL BE SOLELY RESPONSIBLE TO OBTAIN
ALL APPROPRIATELY REQUIRED THIRD PARTY LICENCES.
ALLWINNER SHALL HAVE NO WARRANTY, INDEMNITY OR OTHER OBLIGATIONS WITH RESPECT TO MATTERS
COVERED UNDER ANY REQUIRED THIRD PARTY LICENSE.
YOU ARE SOLELY RESPONSIBLE FOR YOUR USAGE OF THIRD PARTY'S TECHNOLOGY.


THIS SOFTWARE IS PROVIDED BY ALLWINNER"AS IS" AND TO THE MAXIMUM EXTENT
PERMITTED BY LAW, ALLWINNER EXPRESSLY DISCLAIMS ALL WARRANTIES OF ANY KIND,
WHETHER EXPRESS, IMPLIED OR STATUTORY, INCLUDING WITHOUT LIMITATION REGARDING
THE TITLE, NON-INFRINGEMENT, ACCURACY, CONDITION, COMPLETENESS, PERFORMANCE
OR MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE.
IN NO EVENT SHALL ALLWINNER BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT
NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS, OR BUSINESS INTERRUPTION)
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT,
STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED
OF THE POSSIBILITY OF SUCH DAMAGE.
```