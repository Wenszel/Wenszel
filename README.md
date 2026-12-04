## ✨ recent open-source highlights

### https://github.com/expo/expo/pull/52955 - an abstraction over CLMonitor that survives stop and start

CLMonitor crashes when a name is reopened, its teardown can't be awaited and its event stream never yields again once closed, so i designed a SharedMonitor that lives as long as the process and stops by monitoring zero regions


### https://github.com/expo/expo/pull/51515 - extending a query api with the function that actually fits

showed why `eq` and `within` can't express "is a screenshot" on a set-valued field, and added `contains` as the missing set relation instead of bending the existing ones


### https://github.com/expo/expo/pull/53788 - one cross-platform api over pickers that behave differently

designed a permissionless contact picker around a feature that only fully exists from android 17 and works differently on ios, weighing for each limitation whether to throw, return `null` or document it


### https://github.com/expo/expo/pull/53283 - the violated invariant behind an ios permission race

tracked a background permission request that resolved `denied` under the prompt down to a broken assumption: the requester expected the app to be active, and it wasn't yet right after the foreground prompt
