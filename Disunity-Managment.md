<a name='assembly'></a>
# Disunity.Management

## Overview
[[[/images/Disunity.Management-diagram.png]]](../images/Disunity.Management-diagram.png)

## Contents

- [Crypto](#T-Disunity-Management-Util-Crypto 'Disunity.Management.Util.Crypto')
  - [CalculateManagedPath(target,hashLength)](#M-Disunity-Management-Util-Crypto-CalculateManagedPath-Disunity-Management-Managers-ITarget,System-Nullable{System-Int32}- 'Disunity.Management.Util.Crypto.CalculateManagedPath(Disunity.Management.Managers.ITarget,System.Nullable{System.Int32})')
- [DisunityDistroIdentifier](#T-Disunity-Management-Models-DisunityDistroIdentifier 'Disunity.Management.Models.DisunityDistroIdentifier')
  - [Version](#P-Disunity-Management-Models-DisunityDistroIdentifier-Version 'Disunity.Management.Models.DisunityDistroIdentifier.Version')
- [IPackage](#T-Disunity-Management-Models-IPackage 'Disunity.Management.Models.IPackage')
- [IPackageStore](#T-Disunity-Management-PackageStores-IPackageStore 'Disunity.Management.PackageStores.IPackageStore')
  - [Clear()](#M-Disunity-Management-PackageStores-IPackageStore-Clear 'Disunity.Management.PackageStores.IPackageStore.Clear')
  - [DownloadPackage(fullPackageName,force,cancellationToken)](#M-Disunity-Management-PackageStores-IPackageStore-DownloadPackage-System-String,System-Boolean,System-Threading-CancellationToken- 'Disunity.Management.PackageStores.IPackageStore.DownloadPackage(System.String,System.Boolean,System.Threading.CancellationToken)')
  - [GarbageCollect()](#M-Disunity-Management-PackageStores-IPackageStore-GarbageCollect 'Disunity.Management.PackageStores.IPackageStore.GarbageCollect')
  - [GetPackagePath(fullPackageName)](#M-Disunity-Management-PackageStores-IPackageStore-GetPackagePath-System-String- 'Disunity.Management.PackageStores.IPackageStore.GetPackagePath(System.String)')
- [IProfile](#T-Disunity-Management-Managers-IProfile 'Disunity.Management.Managers.IProfile')
  - [ModVersions](#P-Disunity-Management-Managers-IProfile-ModVersions 'Disunity.Management.Managers.IProfile.ModVersions')
  - [ProfileMeta](#P-Disunity-Management-Managers-IProfile-ProfileMeta 'Disunity.Management.Managers.IProfile.ProfileMeta')
  - [ProfilePath](#P-Disunity-Management-Managers-IProfile-ProfilePath 'Disunity.Management.Managers.IProfile.ProfilePath')
  - [Delete()](#M-Disunity-Management-Managers-IProfile-Delete 'Disunity.Management.Managers.IProfile.Delete')
- [IResolver](#T-Disunity-Management-Util-IResolver 'Disunity.Management.Util.IResolver')
- [ITarget](#T-Disunity-Management-Managers-ITarget 'Disunity.Management.Managers.ITarget')
  - [ActiveProfile](#P-Disunity-Management-Managers-ITarget-ActiveProfile 'Disunity.Management.Managers.ITarget.ActiveProfile')
  - [Profiles](#P-Disunity-Management-Managers-ITarget-Profiles 'Disunity.Management.Managers.ITarget.Profiles')
  - [TargetMeta](#P-Disunity-Management-Managers-ITarget-TargetMeta 'Disunity.Management.Managers.ITarget.TargetMeta')
  - [Delete()](#M-Disunity-Management-Managers-ITarget-Delete 'Disunity.Management.Managers.ITarget.Delete')
- [ITargetManager](#T-Disunity-Management-Managers-ITargetManager 'Disunity.Management.Managers.ITargetManager')
  - [Targets](#P-Disunity-Management-Managers-ITargetManager-Targets 'Disunity.Management.Managers.ITargetManager.Targets')
  - [InitTarget(executablePath,disunityVersion)](#M-Disunity-Management-Managers-ITargetManager-InitTarget-System-String,System-String- 'Disunity.Management.Managers.ITargetManager.InitTarget(System.String,System.String)')
  - [LoadTargets()](#M-Disunity-Management-Managers-ITargetManager-LoadTargets 'Disunity.Management.Managers.ITargetManager.LoadTargets')
- [Management](#T-Disunity-Management-Management 'Disunity.Management.Management')
  - [Create(config)](#M-Disunity-Management-Management-Create-Microsoft-Extensions-Configuration-IConfiguration- 'Disunity.Management.Management.Create(Microsoft.Extensions.Configuration.IConfiguration)')
- [ManagementOptions](#T-Disunity-Management-Options-ManagementOptions 'Disunity.Management.Options.ManagementOptions')
  - [RootPath](#P-Disunity-Management-Options-ManagementOptions-RootPath 'Disunity.Management.Options.ManagementOptions.RootPath')
- [ModIdentifier](#T-Disunity-Management-Models-ModIdentifier 'Disunity.Management.Models.ModIdentifier')
  - [ModSlug](#P-Disunity-Management-Models-ModIdentifier-ModSlug 'Disunity.Management.Models.ModIdentifier.ModSlug')
  - [OwnerSlug](#P-Disunity-Management-Models-ModIdentifier-OwnerSlug 'Disunity.Management.Models.ModIdentifier.OwnerSlug')
  - [Version](#P-Disunity-Management-Models-ModIdentifier-Version 'Disunity.Management.Models.ModIdentifier.Version')
- [ObservableDictionary\`2](#T-Disunity-Management-Util-ObservableDictionary`2 'Disunity.Management.Util.ObservableDictionary`2')
  - [#ctor()](#M-Disunity-Management-Util-ObservableDictionary`2-#ctor 'Disunity.Management.Util.ObservableDictionary`2.#ctor')
  - [#ctor()](#M-Disunity-Management-Util-ObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}- 'Disunity.Management.Util.ObservableDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1})')
  - [Item](#P-Disunity-Management-Util-ObservableDictionary`2-Item-`0- 'Disunity.Management.Util.ObservableDictionary`2.Item(`0)')
  - [Keys](#P-Disunity-Management-Util-ObservableDictionary`2-Keys 'Disunity.Management.Util.ObservableDictionary`2.Keys')
  - [Values](#P-Disunity-Management-Util-ObservableDictionary`2-Values 'Disunity.Management.Util.ObservableDictionary`2.Values')
  - [Add(key,value)](#M-Disunity-Management-Util-ObservableDictionary`2-Add-`0,`1- 'Disunity.Management.Util.ObservableDictionary`2.Add(`0,`1)')
  - [ContainsKey(key)](#M-Disunity-Management-Util-ObservableDictionary`2-ContainsKey-`0- 'Disunity.Management.Util.ObservableDictionary`2.ContainsKey(`0)')
  - [RaisePropertyChanged()](#M-Disunity-Management-Util-ObservableDictionary`2-RaisePropertyChanged-System-ComponentModel-PropertyChangedEventArgs- 'Disunity.Management.Util.ObservableDictionary`2.RaisePropertyChanged(System.ComponentModel.PropertyChangedEventArgs)')
  - [Remove(key)](#M-Disunity-Management-Util-ObservableDictionary`2-Remove-`0- 'Disunity.Management.Util.ObservableDictionary`2.Remove(`0)')
  - [TryGetValue(key,value)](#M-Disunity-Management-Util-ObservableDictionary`2-TryGetValue-`0,`1@- 'Disunity.Management.Util.ObservableDictionary`2.TryGetValue(`0,`1@)')
- [PackageIdentifier](#T-Disunity-Management-Models-PackageIdentifier 'Disunity.Management.Models.PackageIdentifier')
  - [Id](#P-Disunity-Management-Models-PackageIdentifier-Id 'Disunity.Management.Models.PackageIdentifier.Id')
  - [Validate()](#M-Disunity-Management-Models-PackageIdentifier-Validate 'Disunity.Management.Models.PackageIdentifier.Validate')
- [PackageStoreExtensions](#T-Disunity-Management-Extensions-PackageStoreExtensions 'Disunity.Management.Extensions.PackageStoreExtensions')
  - [GetPackagePath(store,packageName,versionNumber)](#M-Disunity-Management-Extensions-PackageStoreExtensions-GetPackagePath-Disunity-Management-PackageStores-IPackageStore,System-String,System-String- 'Disunity.Management.Extensions.PackageStoreExtensions.GetPackagePath(Disunity.Management.PackageStores.IPackageStore,System.String,System.String)')
  - [GetPackagePath(store,owner,modName,versionNumber)](#M-Disunity-Management-Extensions-PackageStoreExtensions-GetPackagePath-Disunity-Management-PackageStores-IPackageStore,System-String,System-String,System-String- 'Disunity.Management.Extensions.PackageStoreExtensions.GetPackagePath(Disunity.Management.PackageStores.IPackageStore,System.String,System.String,System.String)')
- [ProfileMeta](#T-Disunity-Management-Models-ProfileMeta 'Disunity.Management.Models.ProfileMeta')
  - [DisunityDistro](#P-Disunity-Management-Models-ProfileMeta-DisunityDistro 'Disunity.Management.Models.ProfileMeta.DisunityDistro')
  - [Id](#P-Disunity-Management-Models-ProfileMeta-Id 'Disunity.Management.Models.ProfileMeta.Id')
  - [Mods](#P-Disunity-Management-Models-ProfileMeta-Mods 'Disunity.Management.Models.ProfileMeta.Mods')
  - [Targets](#P-Disunity-Management-Models-ProfileMeta-Targets 'Disunity.Management.Models.ProfileMeta.Targets')
- [SymbolicLinkReparseData](#T-Disunity-Management-Util-SymbolicLinkReparseData 'Disunity.Management.Util.SymbolicLinkReparseData')
- [TargetMeta](#T-Disunity-Management-Models-TargetMeta 'Disunity.Management.Models.TargetMeta')
  - [ActiveProfile](#P-Disunity-Management-Models-TargetMeta-ActiveProfile 'Disunity.Management.Models.TargetMeta.ActiveProfile')
  - [DisplayName](#P-Disunity-Management-Models-TargetMeta-DisplayName 'Disunity.Management.Models.TargetMeta.DisplayName')
  - [ExecutablePath](#P-Disunity-Management-Models-TargetMeta-ExecutablePath 'Disunity.Management.Models.TargetMeta.ExecutablePath')
  - [Id](#P-Disunity-Management-Models-TargetMeta-Id 'Disunity.Management.Models.TargetMeta.Id')
  - [LatestHash](#P-Disunity-Management-Models-TargetMeta-LatestHash 'Disunity.Management.Models.TargetMeta.LatestHash')
  - [ManagedPath](#P-Disunity-Management-Models-TargetMeta-ManagedPath 'Disunity.Management.Models.TargetMeta.ManagedPath')
  - [Profiles](#P-Disunity-Management-Models-TargetMeta-Profiles 'Disunity.Management.Models.TargetMeta.Profiles')
  - [Slug](#P-Disunity-Management-Models-TargetMeta-Slug 'Disunity.Management.Models.TargetMeta.Slug')
- [VersionSet](#T-Disunity-Management-Models-VersionSet 'Disunity.Management.Models.VersionSet')
  - [Id](#P-Disunity-Management-Models-VersionSet-Id 'Disunity.Management.Models.VersionSet.Id')
  - [Packages](#P-Disunity-Management-Models-VersionSet-Packages 'Disunity.Management.Models.VersionSet.Packages')
  - [VersionSetPackages](#P-Disunity-Management-Models-VersionSet-VersionSetPackages 'Disunity.Management.Models.VersionSet.VersionSetPackages')

<a name='T-Disunity-Management-Util-Crypto'></a>
## Crypto `type`

##### Namespace

Disunity.Management.Util

<a name='M-Disunity-Management-Util-Crypto-CalculateManagedPath-Disunity-Management-Managers-ITarget,System-Nullable{System-Int32}-'></a>
### CalculateManagedPath(target,hashLength) `method`

##### Summary

Calculate the managed path for a target by hashing the target's executable path

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| target | [Disunity.Management.Managers.ITarget](#T-Disunity-Management-Managers-ITarget 'Disunity.Management.Managers.ITarget') |  |
| hashLength | [System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Int32}') |  |

<a name='T-Disunity-Management-Models-DisunityDistroIdentifier'></a>
## DisunityDistroIdentifier `type`

##### Namespace

Disunity.Management.Models

<a name='P-Disunity-Management-Models-DisunityDistroIdentifier-Version'></a>
### Version `property`

##### Summary

The version segment parsed out of the [Id](#P-Disunity-Management-Models-PackageIdentifier-Id 'Disunity.Management.Models.PackageIdentifier.Id')

<a name='T-Disunity-Management-Models-IPackage'></a>
## IPackage `type`

##### Namespace

Disunity.Management.Models

##### Summary

Represents a resolved

<a name='T-Disunity-Management-PackageStores-IPackageStore'></a>
## IPackageStore `type`

##### Namespace

Disunity.Management.PackageStores

##### Summary

A general interface for handling downloading and storing the various online archives (mods, disunity distro, etc)

<a name='M-Disunity-Management-PackageStores-IPackageStore-Clear'></a>
### Clear() `method`

##### Summary

Wipes the store and removes all downloaded entities

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Disunity-Management-PackageStores-IPackageStore-DownloadPackage-System-String,System-Boolean,System-Threading-CancellationToken-'></a>
### DownloadPackage(fullPackageName,force,cancellationToken) `method`

##### Summary

Download the specified package into the package store.

##### Returns

The absolute path to the downloaded package

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fullPackageName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full package name (ie owner_mod_version or disunity_version) |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | When true, will always download, even if the specified mod is already downloaded |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') |  |

##### Remarks

Will skip download by default if the specified package has already been downloaded

<a name='M-Disunity-Management-PackageStores-IPackageStore-GarbageCollect'></a>
### GarbageCollect() `method`

##### Summary

Run the garbage collector

##### Parameters

This method has no parameters.

##### Remarks

Checks for and removes the following:

<a name='M-Disunity-Management-PackageStores-IPackageStore-GetPackagePath-System-String-'></a>
### GetPackagePath(fullPackageName) `method`

##### Summary

Get the absolute path for a given package

##### Returns

The absolute path to the package specified, or null if not found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fullPackageName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full package name (ie owner_mod_version or disunity_version) |

<a name='T-Disunity-Management-Managers-IProfile'></a>
## IProfile `type`

##### Namespace

Disunity.Management.Managers

##### Summary

Contains management features for Profiles

<a name='P-Disunity-Management-Managers-IProfile-ModVersions'></a>
### ModVersions `property`

##### Summary

A dictionary containing the mods and version restrictions.

<a name='P-Disunity-Management-Managers-IProfile-ProfileMeta'></a>
### ProfileMeta `property`

##### Summary

The metadata for the managed profile.

<a name='P-Disunity-Management-Managers-IProfile-ProfilePath'></a>
### ProfilePath `property`

##### Summary

Absolute path to this profile's directory

<a name='M-Disunity-Management-Managers-IProfile-Delete'></a>
### Delete() `method`

##### Summary

Delete this profile's backing files and cleanup meta data from the internal db

##### Parameters

This method has no parameters.

<a name='T-Disunity-Management-Util-IResolver'></a>
## IResolver `type`

##### Namespace

Disunity.Management.Util

##### Summary

A utility for resolving version requirements into concrete [VersionSet](#T-Disunity-Management-Models-VersionSet 'Disunity.Management.Models.VersionSet')s

<a name='T-Disunity-Management-Managers-ITarget'></a>
## ITarget `type`

##### Namespace

Disunity.Management.Managers

##### Summary

Contains management features for targets

<a name='P-Disunity-Management-Managers-ITarget-ActiveProfile'></a>
### ActiveProfile `property`

##### Summary

The currently active profile.

##### Remarks

Setting this property will cause the active profile to be altered in the internal db,
however it is up to the caller to synchronize the filesystem after the change

<a name='P-Disunity-Management-Managers-ITarget-Profiles'></a>
### Profiles `property`

##### Summary

A set of all profiles associated with this target.

##### Remarks

Modifying this set will automatically adjust the internal db, however it is up to the caller
to synchronize the filesystem after changes are made

<a name='P-Disunity-Management-Managers-ITarget-TargetMeta'></a>
### TargetMeta `property`

##### Summary

The meta data for this managed target

<a name='M-Disunity-Management-Managers-ITarget-Delete'></a>
### Delete() `method`

##### Summary

Removes the target from the internal db

##### Parameters

This method has no parameters.

##### Remarks

Be aware that it is up to the caller to synchronize the filesystem after calling this method

<a name='T-Disunity-Management-Managers-ITargetManager'></a>
## ITargetManager `type`

##### Namespace

Disunity.Management.Managers

<a name='P-Disunity-Management-Managers-ITargetManager-Targets'></a>
### Targets `property`

##### Summary

A list of all managed targets

<a name='M-Disunity-Management-Managers-ITargetManager-InitTarget-System-String,System-String-'></a>
### InitTarget(executablePath,disunityVersion) `method`

##### Summary

Configure a new target with the given disunity version or latest available version

##### Returns

The newly created [Target](#T-Disunity-Management-Managers-Target 'Disunity.Management.Managers.Target') or null

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| executablePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to the target executable |
| disunityVersion | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The desired disunity version to install in the default profile. Null for latest compatible version |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') |  |

<a name='M-Disunity-Management-Managers-ITargetManager-LoadTargets'></a>
### LoadTargets() `method`

##### Summary

Find and parse all managed target directories within [](#!-path 'path')

##### Returns

A [List\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List`1 'System.Collections.Generic.List`1') of all the found [Target](#T-Disunity-Management-Managers-Target 'Disunity.Management.Managers.Target')s.

##### Parameters

This method has no parameters.

<a name='T-Disunity-Management-Management'></a>
## Management `type`

##### Namespace

Disunity.Management

##### Summary

Entry point into the Disunity.Management layer.

##### Remarks

Please use the static [Create](#M-Disunity-Management-Management-Create-Microsoft-Extensions-Configuration-IConfiguration- 'Disunity.Management.Management.Create(Microsoft.Extensions.Configuration.IConfiguration)') method to get instances of the Management class.

<a name='M-Disunity-Management-Management-Create-Microsoft-Extensions-Configuration-IConfiguration-'></a>
### Create(config) `method`

##### Summary

Configures all internal services and creates an instances of [Management](#T-Disunity-Management-Management 'Disunity.Management.Management')

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| config | [Microsoft.Extensions.Configuration.IConfiguration](#T-Microsoft-Extensions-Configuration-IConfiguration 'Microsoft.Extensions.Configuration.IConfiguration') | The configuration to use for this instance |

<a name='T-Disunity-Management-Options-ManagementOptions'></a>
## ManagementOptions `type`

##### Namespace

Disunity.Management.Options

<a name='P-Disunity-Management-Options-ManagementOptions-RootPath'></a>
### RootPath `property`

##### Summary

Root path for all files managed by disunity.

##### Remarks

Defaults to \`[ApplicationData](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Environment.SpecialFolder.ApplicationData 'System.Environment.SpecialFolder.ApplicationData')/disunity\`

<a name='T-Disunity-Management-Models-ModIdentifier'></a>
## ModIdentifier `type`

##### Namespace

Disunity.Management.Models

<a name='P-Disunity-Management-Models-ModIdentifier-ModSlug'></a>
### ModSlug `property`

##### Summary

The mod segment parsed out of the [Id](#P-Disunity-Management-Models-PackageIdentifier-Id 'Disunity.Management.Models.PackageIdentifier.Id')

<a name='P-Disunity-Management-Models-ModIdentifier-OwnerSlug'></a>
### OwnerSlug `property`

##### Summary

The owner segment parsed out of the [Id](#P-Disunity-Management-Models-PackageIdentifier-Id 'Disunity.Management.Models.PackageIdentifier.Id')

<a name='P-Disunity-Management-Models-ModIdentifier-Version'></a>
### Version `property`

##### Summary

The version segment parsed out of the [Id](#P-Disunity-Management-Models-PackageIdentifier-Id 'Disunity.Management.Models.PackageIdentifier.Id')

<a name='T-Disunity-Management-Util-ObservableDictionary`2'></a>
## ObservableDictionary\`2 `type`

##### Namespace

Disunity.Management.Util

##### Summary

Provides a dictionary for use with data binding.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | Specifies the type of the keys in this collection. |
| TValue | Specifies the type of the values in this collection. |

<a name='M-Disunity-Management-Util-ObservableDictionary`2-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes an instance of the class.

##### Parameters

This constructor has no parameters.

<a name='M-Disunity-Management-Util-ObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### #ctor() `constructor`

##### Summary

Initializes an instance of the class using another dictionary as 
the key/value store.

##### Parameters

This constructor has no parameters.

<a name='P-Disunity-Management-Util-ObservableDictionary`2-Item-`0-'></a>
### Item `property`

##### Summary

Gets or sets the element with the specified key.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key. |

<a name='P-Disunity-Management-Util-ObservableDictionary`2-Keys'></a>
### Keys `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2').

##### Returns

An [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') containing the keys of the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2').

<a name='P-Disunity-Management-Util-ObservableDictionary`2-Values'></a>
### Values `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2').

##### Returns

An [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') containing the values in the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2').

<a name='M-Disunity-Management-Util-ObservableDictionary`2-Add-`0,`1-'></a>
### Add(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The object to use as the key of the element to add. |
| value | [\`1](#T-`1 '`1') | The object to use as the value of the element to add. |

<a name='M-Disunity-Management-Util-ObservableDictionary`2-ContainsKey-`0-'></a>
### ContainsKey(key) `method`

##### Summary

Determines whether the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2') contains an element with the specified key.

##### Returns

true if the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2') contains an element with the key; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'). |

<a name='M-Disunity-Management-Util-ObservableDictionary`2-RaisePropertyChanged-System-ComponentModel-PropertyChangedEventArgs-'></a>
### RaisePropertyChanged() `method`

##### Summary

Allows derived classes to raise custom property changed events.

##### Parameters

This method has no parameters.

<a name='M-Disunity-Management-Util-ObservableDictionary`2-Remove-`0-'></a>
### Remove(key) `method`

##### Summary

Removes the element with the specified key from the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2').

##### Returns

true if the element is successfully removed; otherwise, false.  This method also returns false if `key` was not found in the original [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove. |

<a name='M-Disunity-Management-Util-ObservableDictionary`2-TryGetValue-`0,`1@-'></a>
### TryGetValue(key,value) `method`

##### Summary

Gets the value associated with the specified key.

##### Returns

true if the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2') contains an element with the specified key; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key whose value to get. |
| value | [\`1@](#T-`1@ '`1@') | When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the `value` parameter. This parameter is passed uninitialized. |

<a name='T-Disunity-Management-Models-PackageIdentifier'></a>
## PackageIdentifier `type`

##### Namespace

Disunity.Management.Models

##### Summary

Represents a unique identifier for generic packages

<a name='P-Disunity-Management-Models-PackageIdentifier-Id'></a>
### Id `property`

##### Summary

Id string for this package. Should be the minimal string necessary to uniquely identify this package

<a name='M-Disunity-Management-Models-PackageIdentifier-Validate'></a>
### Validate() `method`

##### Summary

Check whether the stored [Id](#P-Disunity-Management-Models-PackageIdentifier-Id 'Disunity.Management.Models.PackageIdentifier.Id') is validate. Default implementation always returns true

##### Returns



##### Parameters

This method has no parameters.

<a name='T-Disunity-Management-Extensions-PackageStoreExtensions'></a>
## PackageStoreExtensions `type`

##### Namespace

Disunity.Management.Extensions

<a name='M-Disunity-Management-Extensions-PackageStoreExtensions-GetPackagePath-Disunity-Management-PackageStores-IPackageStore,System-String,System-String-'></a>
### GetPackagePath(store,packageName,versionNumber) `method`

##### Summary

A helper method for [GetPackagePath](#M-Disunity-Management-PackageStores-IPackageStore-GetPackagePath-System-String- 'Disunity.Management.PackageStores.IPackageStore.GetPackagePath(System.String)') to provide the package name and version number separately

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| store | [Disunity.Management.PackageStores.IPackageStore](#T-Disunity-Management-PackageStores-IPackageStore 'Disunity.Management.PackageStores.IPackageStore') |  |
| packageName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The package name (either owner_mod or disunity) |
| versionNumber | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The version number to use |

<a name='M-Disunity-Management-Extensions-PackageStoreExtensions-GetPackagePath-Disunity-Management-PackageStores-IPackageStore,System-String,System-String,System-String-'></a>
### GetPackagePath(store,owner,modName,versionNumber) `method`

##### Summary

A helper method for [GetPackagePath](#M-Disunity-Management-PackageStores-IPackageStore-GetPackagePath-System-String- 'Disunity.Management.PackageStores.IPackageStore.GetPackagePath(System.String)') to provide the owner, mod and version number separately

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| store | [Disunity.Management.PackageStores.IPackageStore](#T-Disunity-Management-PackageStores-IPackageStore 'Disunity.Management.PackageStores.IPackageStore') |  |
| owner | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| modName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |
| versionNumber | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='T-Disunity-Management-Models-ProfileMeta'></a>
## ProfileMeta `type`

##### Namespace

Disunity.Management.Models

<a name='P-Disunity-Management-Models-ProfileMeta-DisunityDistro'></a>
### DisunityDistro `property`

##### Summary

The disunity distro installed into this profile

<a name='P-Disunity-Management-Models-ProfileMeta-Id'></a>
### Id `property`

##### Summary

Internal id of this profile.

##### Remarks

Used to generate a unique directory for each profile

<a name='P-Disunity-Management-Models-ProfileMeta-Mods'></a>
### Mods `property`

##### Summary

The mod requirements of this profile

<a name='P-Disunity-Management-Models-ProfileMeta-Targets'></a>
### Targets `property`

##### Summary

A list of all targets that are using this profile, either active or in-active

<a name='T-Disunity-Management-Util-SymbolicLinkReparseData'></a>
## SymbolicLinkReparseData `type`

##### Namespace

Disunity.Management.Util

<a name='T-Disunity-Management-Models-TargetMeta'></a>
## TargetMeta `type`

##### Namespace

Disunity.Management.Models

<a name='P-Disunity-Management-Models-TargetMeta-ActiveProfile'></a>
### ActiveProfile `property`

##### Summary

The currently active profile on this target

<a name='P-Disunity-Management-Models-TargetMeta-DisplayName'></a>
### DisplayName `property`

##### Summary

Display name to use for this target when showing to the user. Defaults to name of target as reported by disunity.io

<a name='P-Disunity-Management-Models-TargetMeta-ExecutablePath'></a>
### ExecutablePath `property`

##### Summary

Absolute path to the target executable

<a name='P-Disunity-Management-Models-TargetMeta-Id'></a>
### Id `property`

##### Summary

Internal Id for this target. Used mostly for linking references

<a name='P-Disunity-Management-Models-TargetMeta-LatestHash'></a>
### LatestHash `property`

##### Summary

The most recent hash calculated by the management layer for the target

##### Remarks

Used mostly for detecting and validating target versions

<a name='P-Disunity-Management-Models-TargetMeta-ManagedPath'></a>
### ManagedPath `property`

##### Summary

Relative path from the root of managed target dirs to this target's dir

<a name='P-Disunity-Management-Models-TargetMeta-Profiles'></a>
### Profiles `property`

##### Summary

All profiles associated with this target

<a name='P-Disunity-Management-Models-TargetMeta-Slug'></a>
### Slug `property`

##### Summary

The unique slug for the target to use when looking up data from disunity.io

<a name='T-Disunity-Management-Models-VersionSet'></a>
## VersionSet `type`

##### Namespace

Disunity.Management.Models

<a name='P-Disunity-Management-Models-VersionSet-Id'></a>
### Id `property`

##### Summary

Internal id of the version set. Used only for reference linking

<a name='P-Disunity-Management-Models-VersionSet-Packages'></a>
### Packages `property`

##### Summary

A list of all packages. For now, to add or remove a package, make a new list and assign to to this property

<a name='P-Disunity-Management-Models-VersionSet-VersionSetPackages'></a>
### VersionSetPackages `property`

##### Summary

Internal list of packages used by the database system. There is not need to modify this list directly
