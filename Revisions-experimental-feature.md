Intro
-----

The goal is to achieve package immutability so nothing in the server is ever removed.
There are two levels of revisions:

- Recipe revisions  (RREV): Every time you upload a recipe or package with changes, you will be creating a different recipe revision. 

- Binary package revisions (PREV): At the same time, for the same recipe revision, if you upload a different binary package for the same configuration (same package id for the same recipe revision for example for Linux/GCC 5/Debug),  you will get a new package revision.

The revisions can be specified when you write a reference (in the recipe requires, or in a reference in a conan install command…) but if you don’t specify a revision the server will retrieve the LATEST REVISION.

Now, the references look like these:

```
lib/1.0@conan/stable (latest RREV and PREV)
lib/1.0@conan/stable#RREV (latest PREV for the specified RREV)

lib/1.0@conan/stable#RREV:PACKAGE_ID (latest PREV for a concrete recipe revision)
lib/1.0@conan/stable#RREV:PACKAGE_ID#PREV (concrete PREV)
```

The revision for a recipe is calculated in the client, and will be based on:
- SCM revision (if scm feature is used. e.g => git commit)
- If not scm in a recipe => Checksum hash of the recipe manifest.

The revision for a binary package is calculated also in the client and it is ALWAYS the hash of the package contents (hash of the manifest)

The revision is sent during the upload, so the server knows where to store a recipe.
Normally, the artifactory repository will have only create permissions, but not delete/overwrite, so if you try to upload the same revision with different contents it will fail, but it is unlikely it happens unless something is wrong.

In the client there is only one revision at the same time, in the server can be any number of revisions.

Revisions deployment plan
-------------------------

**Stage 0**, all blocked (current): V2 is blocked in the client. We merged the code at 1.10.0 to start building on top on it (because it is huge). The server will change the storage directories layout to start storing the recipes and packages with a subfolder corresponding to the revision. When the protocol is v1 (blocked) everything is stored in the revision “0”.

**Stage 1**, compatibility mode (still not decided in which version): V2 is unlocked in the client but the client starts to talk v2 and because of that, the server starts storing real revisions.
But, the client, among other reasons, has to be compatible with the 1.X behavior:
Imagine we create a recipe and many binaries for all the operating systems, and then we realized that the recipe for the Windows platform has a bug. We change the recipe and upload the recipe, generating only new binaries for windows. Without compatibility mode, a new fresh client installation will find the latest revision of the recipe and because of that it will ONLY locate the binaries for windows. 

So, basically, with the compatibility mode, the server iterates the RREVs in the storage until a package_id is found. Also some other tricks are done with the remove and the search to keep the same behavior than v1 with an old server.

The general idea is, you shouldn't notice any difference in the client, but the server should be storing all the revisions.

**Stage 2 (full revisions mode)**: Probably this mode will only be enabled in CI processes, keeping the development clients in compatibility mode to “try and mix” recipes and packages. With this mode, only the package binaries for a specific recipe revision will be available. We still don’t know if developer machines will use this mode ever, but it is very important for CI flows. Etc.

## Testing/playing with Revisions

- Enabling stage 0 (merged but blocked): 
Just install Conan 1.10.1 (when released, 1.10.0 has the server broken :P)

- Enabling stage 1 (compatibility mode):
To activate ApiV2 in the client you have to set `CONAN_API_V2_BLOCKED=0` in the client.

- Enabling stage 2 (full revisions mode):
Set `CONAN_CLIENT_REVISIONS_ENABLED=1` in the client.

