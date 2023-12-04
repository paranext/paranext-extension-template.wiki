Platform.Bible exposes data providers on the [PAPI](https://github.com/paranext/paranext-extension-template/wiki/PAPI) for extensions to use. Feel free to interact with these providers in your own extensions. Following are important data providers for use in Scripture-related activities.

# Scripture Project Data Providers

The following project data providers provide access to project data related to Scripture.

## Paratext Standard Project Data Provider

The [Paratext Standard Project Data Provider](https://github.com/paranext/paranext-core/blob/main/extensions/src/usfm-data-provider/index.d.ts#L124) provides project data for projects that are specifically saved on disk in Paratext 9 format.

This Project Data Provider operates on projects of `projectType` `ParatextStandard`.

Note: a number of the API functions are not yet implemented.

**WARNING**: This project data provider may be deprecated and/or removed in subsequent updates. It is currently intended to be a quick head start on getting Scripture data.

## (Planned) Platform Scripture Project Data Provider

The Platform Scripture Project Data Provider provides project data for Scripture projects.

Note: this will replace the [Paratext Standard Project Data Provider](#paratext-standard-project-data-provider) and will likely operate very similarly but will work with more projects.

# Scripture-related Data Providers

## (Planned) Platform Project Notes Data Provider

The [Project Notes Data Provider](https://github.com/paranext/paranext-core/blob/main/extensions/src/project-notes-data-provider/index.d.ts#L228) provides project note information for Scripture projects.