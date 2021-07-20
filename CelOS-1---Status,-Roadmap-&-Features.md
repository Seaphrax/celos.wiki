# Schedule for and Status of the CelOS 1 Development Cycle
* [Status](#status)
* [Roadmap](#roadmap)
* [Planned features](#planned)

<hr>

<div id="status">

### CelOS 1 Status:
CelOS 1 is currently in the `Beta` phase of development.

</div>

<hr>

<div id="roadmap">

### CelOS 1 release roadmap:
This is the official roadmap for the release of CelOS 1. The dates laid out in the roadmap are dependant on our ability to solve any current outstanding issues and tasks within the required time frame.

| Dates                  | Tasks                                                                                                                                                                                                                                                                        |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| June 2021 (Finished)              | Minor issues and tasks within CelOS will be worked upon, along with  this there will be some basic feature enhancements to the system.                                                                                                                                       |
| July 2021 (Finished)              | At this stage we will be releasing `CelOS 1 [Beta v2.0]` as we will be recreating the distribution from Ubuntu source again. During this stage we will be tackling more urgent issues present within CelOS, such as GRUB being unable to install itself on UEFI systems.     |
| September-October 2021 | Towards the end of September or October we should be at a stage to release the first "release candidate" for CelOS 1, this will come after many bug fixes and enhancements to the system.                                                                                    |
| January 2022           | We will begin testing CelOS 1 on hardware for issues present within the distribution, and we will release patches to the release candidate if any are present. Along with this we will continue to work on translating slides from ubiquity-slideshow into native languages. |
| April 2022:            | Once we feel that we have adequately tested CelOS 1, we will then release this version of the distribution!                                                                                                                                                                  |
| July 2022:             | In July we will elect a maintenance team for CelOS 1, which will oversee the continued maintenance to CelOS 1 until EOL in 2024.                                                                                                                                             |

</div>

<hr>

<div id="planned">

### Planned features for CelOS 1:

CelOS 1 is the first version of the CelOS Linux Distribution and so we will outline some key, critical features that need to be noted:

#### Outstanding tasks and issues:

* [Translate Ubiquity slides](https://github.com/Cobweb-Development/celos/issues/12) - Slides in ubiquity-slideshow need to be translated into native languages.
* [Add minimal install option](https://github.com/Cobweb-Aclevo/celos/issues/37) - Add a minimal install option

#### Completed tasks and issues:

* Flatpak as the main package manager - Most applications preinstalled, along with new applications, should be installed from Flatpak rather than apt
* [GNOME Software](https://github.com/Cobweb-Development/celos/issues/4) - GNOME Software should be present on the system as a simple GUI method of installing applications, furthermore it should come preloaded with the Flatpak plugin.
* [Default GNOME Desktop](https://github.com/Cobweb-Development/celos/issues/7) - CelOS should ship with gnome-session as its default desktop environment
* [GDM Customisations](https://github.com/Cobweb-Development/celos/issues/6) - GDM should have the default GNOME colour scheme rather than the Yaru colour scheme.
* [Update Ubiquity](https://github.com/Cobweb-Development/celos/issues/5) - Update the CelOS installer to display information relevant to CelOS
* [Remove ubuntu-greeter](https://github.com/Cobweb-Development/celos/issues/10) - Remove the Ubuntu greeter
* [UEFI Support](https://github.com/Cobweb-Development/celos/issues/18) - As of right now the distribution is unable to install GRUB on UEFI systems due to a bug, and so CelOS is unable to boot.
* [Remove gnome-greeter](https://github.com/Cobweb-Development/celos/issues/13) - I wish to remove the GNOME greeter on first login as it has Ubuntu branding.
* [Install flatseal](https://github.com/Cobweb-Development/celos/issues/17) - Flatseal will be detrimental to CelOS, as it is a GUI flatpak permissions manager, which allows users to modify the permissions of applications installed upon their system
* [Ubuntu logo on Ubiquity installer](https://github.com/Cobweb-Development/celos/issues/15) - There is an image with an Ubuntu logo present in the Ubiquity installer, this image will need to be modified to remove this logo.
* [Display warning when installing via apt](https://github.com/Cobweb-Development/celos/issues/19) - When installing an application from apt in the terminal, a warning will pop-up first stating that Flatpak is preferred due to sandboxing.
* [Hide some Ubuntu application icons](https://github.com/Cobweb-Development/celos/issues/11) - Livepatch and support icons need to be hidden.
* [GRUB still says Ubuntu](https://github.com/Cobweb-Development/celos/issues/9) - The GRUB still says "Ubuntu" rather than "CelOS 1"
* [Add appindicator + minimise/maximise buttons](https://github.com/Cobweb-Aclevo/celos/issues/30) - Add minimise/maximise and appindicators to help improve the user experience.
* [Change id in /etc/os-release](https://github.com/Cobweb-Aclevo/celos/issues/29)
* [Minor changes to ubiquity installer](https://github.com/Cobweb-Aclevo/celos/issues/26)


</div>