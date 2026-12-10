# SafeInCloud-2-KeePass

A **[KeePass 2.xx](https://keepass.info/)** import plugin for **[SafeInCloud](https://www.safe-in-cloud.com/)** databases. Supports both encrypted `.db` files and exported `.xml` files, including embedded files, images, and **[KeeOtp](https://bitbucket.org/devinmartin/keeotp/wiki/Home)**-compatible TOTP fields.

*(Forked from [Alezy80/SIC2KeePass](https://github.com/Alezy80/SIC2KeePass) with updated group, tag, and username-mapping behavior.)*

## Import & Translation Logic

- **Root group + multiple tags (no duplicates):** SafeInCloud labels are imported as KeePass **tags** on each entry instead of creating KeePass groups. All entries are placed in the root database group, so a card with multiple SafeInCloud labels becomes a single KeePass entry with multiple tags.
- **Flexible `UserName` mapping:** Whichever of `login`, `email`, or `phone` appears first on a SafeInCloud card is mapped to KeePass's `UserName` field. Any additional `login`, `email`, or `phone` fields on the same card are kept as advanced attributes under their original field names.
  - *Example:* A card with fields ordered `phone`, `password`, `email`, `login` imports with `phone` as `UserName`, `password` as `Password`, and `email` and `login` as advanced attributes.
- **Protected fields & attachments:** `password`, `pin`, `secret`, and `one_time_password` fields are stored as protected strings. Embedded files and images are imported as entry attachments.

## Installation (Release Asset)

1. Download `SafeInCloudImp.plgx` from the [Releases](https://github.com/jrubin7/SafeInCloud-2-KeePass/releases) page.
2. Copy `SafeInCloudImp.plgx` into your KeePass directory (next to `KeePass.exe`) or into its `Plugins` subfolder.
3. Restart **KeePass** to load the plugin.

*(On Linux, install `mono-complete` if you encounter plugin loading errors.)*

To uninstall, delete `SafeInCloudImp.plgx` from your KeePass directory.

## Importing from SafeInCloud

### Option 1: Encrypted `.db` file (Recommended)
1. Open **KeePass** and open or create a database.
2. Go to `File` → `Import...` and select **SafeInCloud** under **Password Managers**.
3. Select your SafeInCloud database (typically `%LOCALAPPDATA%\SafeInCloud\SafeInCloud.db`), click **OK**, and enter your SafeInCloud password.

### Option 2: Exported `.xml` file
1. In SafeInCloud desktop, go to `File` → `Export` → `As XML`.
2. In **KeePass**, go to `File` → `Import...`, select **SafeInCloud**, and choose the exported `.xml` file.
3. Delete the unencrypted `.xml` file once the import is complete.

## Building from Source

1. Place a portable copy of KeePass 2.xx in `KeePass\`.
2. Run `BuildPLGX.cmd` (or `KeePass.exe --plgx-create`) to generate `SafeInCloudImp.plgx`.

## License

SafeInCloud-2-KeePass contains sources from DotNetZip (`http://dotnetzip.codeplex.com/`) under the Zlib License.

The plugin itself is MIT-licensed:

```
The MIT License (MIT)

Copyright (c) 2016-2018, Alex Zavadsky (Alezy)
Copyright (c) 2026, Jake Rubin (jrubin7)

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be included
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
