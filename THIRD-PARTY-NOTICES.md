# Third-Party Notices

The *Business Rules! (brls)* extension for Visual Studio Code incorporates the software below.
Each component is licensed by its owner under the license reproduced here, not under the
extension's own License Agreement (`LICENSE.md`).

| Component | Version | License | Where it is in the extension |
|---|---|---|---|
| vscode-languageclient | 11.0.0 | MIT | Bundled into `dist/extension.js` |
| vscode-jsonrpc | 10.0.0 | MIT | Bundled into `dist/extension.js` |
| vscode-languageserver-protocol | 3.18.5 | MIT | Bundled into `dist/extension.js` |
| vscode-languageserver-types | 3.18.5 | MIT | Bundled into `dist/extension.js` |
| vscode-languageserver-textdocument | 1.0.16 | MIT | Bundled into `dist/extension.js` |
| semver | 7.8.6 | ISC | Bundled into `dist/extension.js` |
| The Go standard library and runtime | 1.27.0 | BSD-3-Clause | Compiled into `server/brls.exe` and `server/brls` |
| Business Rules! (BR), from Application Development Systems | 5.04 | Business Rules License Agreement | `br/brserver-x64-Release.exe` and `br/brclientdll504-x64-Release-gui.dll`; the agreement is also `br/LICENSE.md` |

## vscode-languageclient, vscode-jsonrpc, vscode-languageserver-protocol, vscode-languageserver-types, vscode-languageserver-textdocument

```
Copyright (c) Microsoft Corporation

All rights reserved.

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED *AS IS*, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

```

## semver

```
The ISC License

Copyright (c) Isaac Z. Schlueter and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR
IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

## The Go standard library and runtime

```
Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Business Rules! (BR)

```
# Business Rules License Agreement

**Licensor:** Application Development Systems, a Texas Corporation ("Licensor")

---

## 1. Grant of License

Licensor grants you ("Licensee") a non-exclusive, non-transferable license to use the *Business
Rules* software (the "Software") for personal, business, and commercial purposes.

## 2. Free Use Tier (Up to 4 Users)

Licensee may use the Software at no cost for configurations supporting up to four (4) concurrent
users. All features included in the free tier may be used for commercial operations without
additional fees.

## 3. Paid Use Tier (More Than 4 Users)

Configurations supporting five (5) or more concurrent users require a paid commercial license.
Licensee must obtain a valid paid license before deploying or enabling access for more than four
users.

## 4. Restrictions

Licensee may **not**, under any circumstances:

- reverse engineer, decompile, disassemble, or otherwise attempt to derive the source code or
  internal design of the Software;
- create derivative works or functional equivalents intended to replicate, replace, or
  substantially duplicate the behavior, architecture, or core functionality of the Software; or
- circumvent licensing limits or user-count restrictions.

## 5. Intellectual Property

The Software is the exclusive intellectual property of the Licensor. This Agreement does not
transfer ownership of the Software, its components, or any related materials.

## 6. Redistribution

Licensee may not redistribute, sublicense, or make the Software available to third parties except
as explicitly permitted in a separate written agreement with the Licensor.

## 7. Warranty & Liability

The Software is provided "as-is," without warranty of any kind. The Licensor is not liable for any
damages arising from use or inability to use the Software.

## 8. Governing Law and Venue

This Agreement is governed by the laws of the State of Texas, without regard to its conflict-of-laws
principles. Any dispute arising out of or relating to this Agreement shall be brought exclusively in
the state or federal courts located in Texas, and each party consents to the personal jurisdiction
of those courts.

## 9. Acceptance

By installing, accessing, or using the Software, Licensee agrees to all terms of this License
Agreement.
```
