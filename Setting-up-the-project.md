## Building

- Clone the repository
- **Important**: Github.com requires client-id and client-secret to access its [API](https://developer.github.com/v3/). These are included in the store version of the apps however these have been removed from the repository (for obvious reasons). You would have to add your [own API Keys](https://developer.github.com/v3/oauth/) (client-id and secret) to run GitIt locally. The location of the files to you **have to change** are:

`<Project_Root>/GithubXamarin.UWP/Assets/ClientId.txt`

`<Project_Root>/GithubXamarin.UWP/Assets/ClientSecret.txt`

`<Project_Root>/GithubXamarin.Droid/Resources/ClientId.txt`

`<Project_Root>/GithubXamarin.Droid/Resources/ClientSecret.txt`

### For Windows:
- Use `x86` config to run app on your local machine.
- Use `ARM` config to run app on your mobile device.
- Using `Any`config can cause problems on various devices.

### For Android:
- You can use any CPU config to run the app.

## Recommended Tools
- [Visual Studio 2015 or greater](https://www.visualstudio.com/vs/)
- Windows UWP SDK
- [Xamarin SDK](https://www.visualstudio.com/xamarin/)
- [Android SDK](https://www.visualstudio.com/xamarin/) (Can be installed along-with Xamarin SDK)
- Pencil (For mockups)

## Recommended Read
- https://developer.microsoft.com/en-us/windows/apps/getstarted
- https://developer.xamarin.com/guides/android/getting_started/