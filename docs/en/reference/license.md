**English** | [Русский](../../ru/reference/license.md)

# License

MeshGarage is free to use for any lawful purpose: personal work and commercial work, including work in companies and studios of any size. The application needs no key, no account, and no network connection. The full terms are in the license agreement on the MeshGarage website.

## About MeshGarage window

To see the version of the application and its license information, click the **?** button <img src="../img/icons/title-help.webp" alt="? button" height="22"> in the title bar.

![The About MeshGarage window.](../img/reference/license_about.webp)

The window shows the version, a short description of the application, and the license lines. **Third-Party Licenses** opens the list of open-source components that MeshGarage includes. The full texts of their licenses are in the `THIRD_PARTY_LICENSES` folder next to the file `MeshGarage.exe`.

## License file

An organization can request a license file at the email address shown in the **About MeshGarage** window. With the license file, this window shows the name of the organization. The file unlocks no features: MeshGarage works the same with a valid file, without a file, and with an expired file.

With a valid file, the **About MeshGarage** window shows the following:

- The license type: **Studio License** or **Evaluation License**
- The organization that the license was issued to
- The number of seats, the end date if the license has one, and the path to the file

### Add the file on one computer

1. Click the **?** button <img src="../img/icons/title-help.webp" alt="? button" height="22"> in the title bar.
2. Click **Add License File**.
3. Select the `.lic` file that your organization received.

   MeshGarage checks the file, and the **About MeshGarage** window shows the license.

MeshGarage does not accept a file that was changed after it was issued, or any file that is not a MeshGarage license. The window states the reason.

### Place the file for many computers

An administrator can place the file once for all users. MeshGarage looks for the file in these places, in this order, and uses the first valid one:

1. The path in the environment variable `MESHGARAGE_LICENSE`.
2. The path passed to the installer with the `/LICENSE=` switch. This path can point to a file in a shared network folder.
3. The application folder, next to `MeshGarage.exe`. The file must be named `license.lic`.
4. The `data` folder, where MeshGarage keeps your preferences (see [Install and start MeshGarage](../getting-started/install.md)). Here too, the file must be named `license.lic`. The file that you add with the **Add License File** button is saved in this folder.

A valid file found at the first or the second path is copied to the `data` folder, so a laptop away from the studio still shows the license. Silent installation is described on the "Deployment for studios" page of the MeshGarage website.

### Expired file

An expired file changes nothing in how the application works. The **About MeshGarage** window shows the end date and the email address at which you can request a new file.

## Privacy

MeshGarage does not check the license over the network, and it sends no data about your models, your boards, or your computer.

## See also

- [Install and start MeshGarage](../getting-started/install.md)
- [Preferences](preferences.md)

---

[← AI agents](../reference/ai-agents.md) | [Contents](../README.md) | [Troubleshooting →](../reference/troubleshooting.md)
