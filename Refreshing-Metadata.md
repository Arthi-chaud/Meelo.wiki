Admin users can request the refresh of local and external metadata.

To do so, on the web app, they can open a resource's context menu and tap the `Refresh Metadata` button. This will open a modal with two buttons: one to refresh local metadata, one to fetch/refresh external metadata.

By default, refreshing **local_ metadata** will only be done for the files that changed since their registration. You can force the refresh to consider all related file by ticking the checkbox.

When refreshing **external_ metadata**, by default, all the external links will be recomputed, meaning that if they have been modified by the user, they will be overwritten. To avoid that, you can ask for the refreshing process only rely on the known external links, and not look for additional ones, by ticking the checkbox.