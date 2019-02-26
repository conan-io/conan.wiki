Intro
-----

The goal of the revisions feature is to achieve automatic package immutability, so nothing in the server is ever changed.
There are two levels of revisions:

- Recipe revisions  (RREV): Every time you upload a recipe with changes, you will be creating a different recipe revision. The revision for a recipe is calculated in the client, and will be based on:
   - Git or SVN commit, Conan will detect the scm details from your conanfile directory to assign a revision.
   - If not scm is detected => The checksum hash of the recipe manifest.
   - There are plans to let the use force Conan to use the "recipe manifest" instead of the scm, for example, when you use a mono-repo with N recipes, it is more convenient to calculate each recipe revision based on its contents and not in the common github repository commit hash.

- Binary package revisions (PREV): At the same time, for the same recipe revision, if you upload a different binary package for the same configuration (same package id for the same recipe revision for example for Linux/GCC 5/Debug), you will get a new package revision. The revision for a binary package is calculated also in the client and it is ALWAYS the hash of the package contents (hash of the manifest)

In the client there is only one revision at the same time, in the server can be any number of revisions.

## Testing/playing with Revisions

- The revisions feature is `opt-in`. If you want to activate it add the `revisions_enabled=1` in your `conan.conf` file or set the env var `CONAN_REVISIONS_ENABLED=1`.

## Why is it an opt-in feature?

- It changes the behavior, mostly of the install, so it cannot be introduced by default until Conan 2.0.
Examples:

    - A client with revisions enabled will be only able to find binary packages that belongs to the installed recipe revision. For example, If you create a recipe and run `conan create . user/channel` and then you modify the recipe and export it `conan export . user/channel`, the binary package generated in the `conan create` command doesn't belong to the new exported recipe, so it won't be located unless the previous recipe is recovered.

    - If you generate and upload N binary packages for a recipe revision, if you upload the revision you HAVE TO generate and upload again the N binaries if you want them to be used with the new recipe.

## Status

In the client: develop branch and from `Conan 1.13`.
In the server: 
   - `conan_server` from develop branch and from `Conan 1.13`.
   - `Artifactory` comming soon.

## More about revisions...

The revisions can be pinned when you write a reference (in the recipe requires, or in a reference in a conan install command…) but if you don’t specify a revision the server will retrieve the LATEST REVISION.

Now, the references look like these:

```
lib/1.0@conan/stable (latest RREV and PREV)
lib/1.0@conan/stable#RREV (latest PREV for the specified RREV)

lib/1.0@conan/stable#RREV:PACKAGE_ID (latest PREV for a concrete recipe revision)
lib/1.0@conan/stable#RREV:PACKAGE_ID#PREV (concrete PREV)
```