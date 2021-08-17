# HabboAPI methods
## getHabbo(identifier, useUniqueId)
Retrieve Habbo information

| Name | Description | Values | Required | Default value |
|------|-------------|--------|----------|---------------|
| identifier | Habbo name or Habbo unique ID | `string` | ✔ | None |
| useUniqueId | The `identifier` passed is a unique ID or not. | `boolean` | ❌ | `false` |
> Returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Habbo](https://github.com/luuis/bobba.js/wiki/Data-types#habbo-object)> object.

## getProfile(identifier)
Retrieve the complete profile of a Habbo

| Name | Description | Values | Required | Default value |
|------|-------------|--------|----------|---------------|
| identifier | Habbo unique ID | `string` | ✔ | None |
> Returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Profile](https://github.com/luuis/bobba.js/wiki/Data-types#profile-object)> object.

## getPhotos(identifier)
Retrieve an array of Photos from the public listing or from a specific Habbo

| Name | Description | Values | Required | Default value |
|------|-------------|--------|----------|---------------|
| identifier | Habbo unique ID | `string` | ❌ | `''` |
> Returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Profile](https://github.com/luuis/bobba.js/wiki/Data-types#photo-object)[]> object of array.

## getGroup(identifier)
Retrieve Group information

| Name | Description | Values | Required | Default value |
|------|-------------|--------|----------|---------------|
| identifier | Group unique ID | `string` | ✔ | None |
> Returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](https://github.com/luuis/bobba.js/wiki/Data-types#group-object)> object.

## getAchievement(identifier)
Retrieve Achievement information

| Name | Description | Values | Required | Default value |
|------|-------------|--------|----------|---------------|
| identifier | Achievement unique ID | `string` | ✔ | None |
> Returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Achievement](https://github.com/luuis/bobba.js/wiki/Data-types#achievement-object)> object.