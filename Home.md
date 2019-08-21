# Disunity

<h3 align="center">A fullstack toolchain for modding Unity games.<h3>
<p align="center">
  <img style="border-radius: 50px" width="256" height="256" src="https://raw.githubusercontent.com/wiki/disunity-hq/disunity/images/logo_512x512.png">
</p>

## Project overview

Disunity components are separated into a number of projects within the
repository:

- `Disunity.Core/` general functionality shared by multiple components
- `Disunity.Editor/` Unity Editor extension for exporting mod archives
- `Disunity.Preloader/` MonoMod preload patcher which implements the Disunity mod-preloader
- `Disunity.Runtime/` Bepinex plugin which implements the Disunity runtime mod-loader
- `Disunity.Management/` functionality covering all aspects of local mod management
- [Disunity.Cli](disunity-cli) a commandline mod manager which utilizes Disunity.Management
- `Disunity.Store/` an ASP.NET Core site implementing the mod store backend
- `Frontend/` a Typescript/Vue.js frontend for the mod store

[[/images/diagram.png]]
