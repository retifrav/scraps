## etc

Various uncategorized things that are not specific to a particular platform and do not deserve their own file (*yet*).

<!-- MarkdownTOC -->

- [Base64](#base64)
    - [Encode](#encode)
    - [Decode](#decode)
    - [Image to Base64 and back](#image-to-base64-and-back)
- [OpenSSL](#openssl)
    - [Check certificate dates](#check-certificate-dates)
    - [x509 certificate](#x509-certificate)
        - [For TLS/SSL HTTPS](#for-tlsssl-https)
        - [For .NET project persisting keys](#for-net-project-persisting-keys)
    - [SHA384 hash for subresource integrity](#sha384-hash-for-subresource-integrity)
- [awk](#awk)
    - [Filter a list](#filter-a-list)
- [pandoc](#pandoc)
    - [HTML from Markdown](#html-from-markdown)
    - [PDF from Markdown](#pdf-from-markdown)
- [Convert a text file from one encoding to another](#convert-a-text-file-from-one-encoding-to-another)
- [Diff and patch files](#diff-and-patch-files)
    - [Several files into a common diff](#several-files-into-a-common-diff)
    - [Diff all files in two directories](#diff-all-files-in-two-directories)
- [Working with FTP](#working-with-ftp)
    - [ftp](#ftp)
    - [lftp](#lftp)
    - [Multiline RegEx replace](#multiline-regex-replace)
- [Check a password for being pwned](#check-a-password-for-being-pwned)
- [Unpacking RPA resources from RenPy](#unpacking-rpa-resources-from-renpy)
- [Run several scripts in parallel](#run-several-scripts-in-parallel)
- [7z](#7z)
- [exiftool](#exiftool)
    - [Information about a file grouped by tags](#information-about-a-file-grouped-by-tags)
    - [Remove privacy-related tags but preserve HDR-related tags](#remove-privacy-related-tags-but-preserve-hdr-related-tags)
    - [List pictures that have GPS data in their EXIF](#list-pictures-that-have-gps-data-in-their-exif)
- [jq](#jq)
    - [Modify vcpkg manifest](#modify-vcpkg-manifest)
        - [Add versions overrides](#add-versions-overrides)
        - [Replace dependencies](#replace-dependencies)
        - [Replace baseline](#replace-baseline)
- [Get CIDR from IP range](#get-cidr-from-ip-range)

<!-- /MarkdownTOC -->

### Base64

#### Encode

Original string: `s0me-pa$$w0rd-01010`.

Several ways to encode it to Base64:

```
$ echo -n "s0me-pa$$w0rd-01010" | base64
czBtZS1wYTE3MTF3MHJkLTAxMDEw

$ echo "s0me-pa$$w0rd-01010" | tr -d "\n" | base64
czBtZS1wYTE3MTF3MHJkLTAxMDEw

$ python -c "import base64; print(base64.b64encode(b's0me-pa$$w0rd-01010').decode('ascii'))"
czBtZS1wYTE3MTF3MHJkLTAxMDEw

$ echo -n s0me-pa$$w0rd-01010 | openssl enc -base64 -A
czBtZS1wYTE3MTF3MHJkLTAxMDEw
```

Note that Node, however, produces a different result:

```
$ node -e "require('readline') .createInterface({input:process.stdin,output:process.stdout,historySize:0}) .question('PAT> ',p => { b64=Buffer.from(p.trim()).toString('base64');console.log(b64);process.exit(); })"
PAT> s0me-pa$$w0rd-01010
czBtZS1wYSQkdzByZC0wMTAxMA==
```

And actually this is the only correct result, because original string contains special characters and those need to be escaped before encoding, for example:

```
echo -n "s0me-pa\$\$w0rd-01010" | base64
czBtZS1wYSQkdzByZC0wMTAxMA==
```

And since there doesn't seem to be a (*convenient enough*) way of handling such escaping automatically, better to put such strings into a file (`tmp.txt`) and encode the file:

```
$ echo -n $(cat tmp.txt) | base64
czBtZS1wYSQkdzByZC0wMTAxMA==
```

#### Decode

Encoded string: `czBtZS1wYSQkdzByZC0wMTAxMA==`.

Several ways to decode it:

```
$ base64 -d <<< "czBtZS1wYSQkdzByZC0wMTAxMA=="
s0me-pa$$w0rd-01010

$ python -c "import base64; print(base64.b64decode(b'czBtZS1wYSQkdzByZC0wMTAxMA==').decode('ascii'))"
s0me-pa$$w0rd-01010
```

#### Image to Base64 and back

Image (*or any other file*) can be encoded into a Base64 string:

``` sh
$ base64 -w0 some.png > encoded.txt
```

or decoded back:

``` sh
$ cat ./file-with-encoded-string.txt | base64 -d > ./image.png
```

### OpenSSL

#### Check certificate dates

HTTPS:

``` sh
$ echo | openssl s_client -connect decovar.dev:443 2>&1 | openssl x509 -noout -dates
```

or STARTTLS:

``` sh
$ echo | openssl s_client -connect outlook.office365.com:587 -starttls smtp 2>&1 | openssl x509 -noout -dates
```

#### x509 certificate

##### For TLS/SSL HTTPS

For localhost HTTPS:

```
$ openssl req -x509 -newkey rsa:2048 -nodes -sha256 \
    -subj '/CN=localhost' -extensions EXT -config <( \
    printf "[dn]\nCN=localhost\n[req]\ndistinguished_name = dn\n[EXT]\nsubjectAltName=DNS:localhost\nkeyUsage=digitalSignature\nextendedKeyUsage=serverAuth") \
    -out localhost.crt -keyout localhost.key
```

or for [Synology DSM](https://github.com/retifrav/scraps/blob/master/synology-dsm.md#issue-a-self-signed-certificate).

##### For .NET project persisting keys

To be used in a .NET Core project for [PersistKeysToFileSystem](https://docs.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-storage-providers?view=aspnetcore-3.1&tabs=visual-studio#file-system).

```
$ openssl req -x509 -newkey rsa:4096 -sha256 -keyout key.pem -out cert.pem -days 365 -nodes -subj "/CN=YOUR-DOMAIN"
$ openssl pkcs12 -inkey key.pem -in cert.pem -export -out cert.pfx -passout pass:YOUR-PASSWORD
```

#### SHA384 hash for subresource integrity

<https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity>

Calculate the hash:

``` sh
$ openssl dgst -sha384 -binary ./js/search.js | openssl base64
KtaR/jXih+79pUu1lBvA9CKrxRwT/MzNwCg9aWj4VkgdWWjsV3IlZqvCe/Z99bNu
```

Use it for `integrity` attribute:

``` html
<script src="/js/search.js" integrity="sha384-KtaR/jXih+79pUu1lBvA9CKrxRwT/MzNwCg9aWj4VkgdWWjsV3IlZqvCe/Z99bNu"></script>
```

### awk

#### Filter a list

To show only open ports for IPv4 protocol:

```
$ netstat -lntup | awk '{ if (($1 == "tcp") && ($6 == "LISTEN")) { print $1, " | ", $4, " | ", $6 } }'
tcp  |  0.0.0.0:22  |  LISTEN
tcp  |  127.0.0.1:631  |  LISTEN
tcp  |  127.0.0.1:25  |  LISTEN
tcp  |  127.0.0.1:8890  |  LISTEN
tcp  |  127.0.0.1:49020  |  LISTEN
```

### pandoc

#### HTML from Markdown

Your custom styles in `mine.css`:

``` css
body {
    max-width: 800px;
    margin: 0 auto;
    padding: 20px 30px;
    hyphens: auto;
    overflow-wrap: break-word;
    text-rendering: optimizeLegibility;
    font-kerning: normal;
}

h1 {
    margin-top: 0;
}

code {
    white-space: pre-wrap;
    font-family: Menlo, Monaco, Consolas, 'Lucida Console', monospace;
    font-size: 60%;
    margin: 0;
    hyphens: manual;
}
```

and then:

``` sh
$ pandoc for-printing-from-browser.md \
    --standalone \
    --embed-resources \
    -V document-css=true \
    --css ./mine.css \
    -o for-printing-from-browser.html
```

where:

- `--standalone` - produces a complete HTML document built from pandoc's default HTML template;
- `--embed-resources` - makes the resulting file to contain all the resources, so no external files;
- `-V document-css=true` - sets the template variable `document-css`, which controls whether pandoc's built-in styles are included. It's normally on by default, but pandoc turns it off as soon as you pass `--css`, so this flag forces it back on, so you get pandoc's defaults plus your own CSS;
    + you can take a look at what it contains by executing `pandoc --print-default-data-file=templates/styles.html`;
- `--css` - adds your custom styles. The default template places it after pandoc's built-in `<style>` block, so your rules override the defaults. Because of `--embed-resources` that file's contents get embedded instead of being linked. You can also repeat `--css` to add more styles;
- `-o` - path to resulting converted file.

When printing from browser you might want (*in the printing dialog*) to disable headers/footers and also set margins to minimum or none.

#### PDF from Markdown

``` sh
$ pandoc /path/to/some.md \
    --from=markdown-implicit_figures --to=pdf --pdf-engine=xelatex \
    --variable mainfont='Verdana' --variable monofont='Input Mono' \
    --variable fontsize='10pt' --variable monofontoptions='Scale=0.9' \
    --variable urlcolor='[HTML]{0000ff}' --variable pagestyle=empty \
    --variable margin-left='20mm' --variable margin-right='20mm' \
    --variable margin-top='20mm' --variable margin-bottom='20mm' \
    --highlight-style haddock \
    --output ./report.pdf
```

### Convert a text file from one encoding to another

``` sh
$ iconv -f windows-1251 -t utf-8 ./doctor-who-s07e02-dinosaurs-on-a-spaceship.srt \
    -o ./doctor-who-s07e02-dinosaurs-on-a-spaceship.srt
```

On Mac OS there is no `-o`, so you'll have to:

``` sh
$ iconv -f windows-1251 -t utf-8 ./doctor-who-s07e02-dinosaurs-on-a-spaceship.srt > ./out.srt \
    && mv ./out.srt ./doctor-who-s07e02-dinosaurs-on-a-spaceship.srt
```

### Diff and patch files

Suppose you got `1.txt` from someone. You created a copy of it (`2.txt`) and made some changes there. You can now compare these two files and create a patch based on their differences:

```
$ diff 1.txt 2.txt > 3.patch
```

Send your patch to the person with the original `1.txt`. He will then be able to apply your patch and get your `2.txt`:

```
$ patch 1.txt 3.patch
```

If he gets errors like:

```
Hunk #1 FAILED at 1 (different line endings).
Hunk #2 FAILED at 3 (different line endings).
Hunk #3 FAILED at 6 (different line endings).
Hunk #4 FAILED at 8 (different line endings).
```

then after running this:

```
$ dos2unix 3.patch
```

the patch should be able to apply.

#### Several files into a common diff

With a structure like this:

``` sh
$ tree /path/to/modified/
├── cmake
│   └── cef_variables.cmake
├── ...
├── CMakeLists.txt
└── libcef_dll
    └── CMakeLists.txt
```

the diffing will be:

``` sh
$ diff --unified --text --strip-trailing-cr \
    /path/to/original/CMakeLists.txt \
    /path/to/modified/CMakeLists.txt \
    > /path/to/001-cmake.diff
$ diff --unified --text --strip-trailing-cr \
    /path/to/original/cmake/cef_variables.cmake \
    /path/to/modified/cmake/cef_variables.cmake \
    >> /path/to/001-cmake.diff
$ diff --unified --text --strip-trailing-cr \
    /path/to/original/libcef_dll/CMakeLists.txt \
    /path/to/modified/libcef_dll/CMakeLists.txt \
    >> /path/to/001-cmake.diff
```

and then in resulting `/path/to/001-cmake.diff` instead of:

``` sh
--- /path/to/original/CMakeLists.txt    2026-06-18 06:05:52.000000000 +0200
+++ /path/to/modified/CMakeLists.txt    2026-07-01 15:28:04.324263140 +0200
```

make (*for every such header*):

``` sh
--- CMakeLists.txt
+++ CMakeLists.txt
```

That patch can be then applied with vcpkg, like the way it is done [here](https://github.com/retifrav/vcpkg-registry/blob/f46db9468ca1af86aed7a156bf86af1498721115/ports/cef/portfile.cmake#L85-L86).

#### Diff all files in two directories

A brief diff just to see which files are different:

``` sh
$ diff -qrN /path/to/one-folder /path/to/another-folder
```

Or a more detailed diff for making a patch (*here left/first path is original Qt sources and right/second path is modified sources*):

``` sh
$ diff -uraBN /home/vasya/downloads/qt-everywhere-src-5.15.2 /home/vasya/programs/qt/src/5.15.2 > some-fixes.patch
```

Then to apply the patch later:

``` sh
$ patch --dry-run -d / -p0 -i /path/to/some-fixes.patch
$ patch -d / -p0 -i /path/to/some-fixes.patch
```

The files that are to be patched need to be where the *left*/*first* file path inside patch file points to. So if you are doing this one a different machine, ensure that original sources are located in that path (*or modify the paths in the patch file*).

Also note that `-d /` and `-p0` arguments are important, without them it will be crying that it can not patch(?) files. You can also set `-p1` there - doesn't seem to make any difference. Some say that the command needs to be run from the root path, but I just ran it from `/tmp` and it was all good anyway.

Works in Git BASH on Windows too.

### Working with FTP

#### ftp

```
$ cd /path/to/where/you/want/to/download/files/

$ ftp some.server.io
Name (some.server.io:name): YOUR-LOGIN
331 Password required for YOUR-LOGIN
Password: YOUR-PASSWORD
230 User YOUR-LOGIN logged in

ftp> ls
ftp> cd some-folder
ftp> ls
ftp> hash
Hash mark printing on (1024 bytes/hash mark).
ftp> tick
Hash mark printing off.
Tick counter printing on (10240 bytes/tick increment).
ftp> get some-file.mp4
```

#### lftp

[lftp](https://en.wikipedia.org/wiki/Lftp) supports [FTPS](https://en.wikipedia.org/wiki/FTPS).

Create a config file:

``` sh
$ nano ~/.lftprc
```
```
set ftps:initial-prot P
set ftp:ssl-allow true
set ftp:ssl-force true
set ftp:ssl-protect-data false
set ftp:ssl-protect-list true
set ssl:verify-certificate false

open some.server:21
user USERNAME PASSWORD
```

Connect and download some file:

``` sh
$ lftp
lftp USERNAME@some.server:~> ls
drwxr-xr-x   2 USERNAME  USERNAME         6 Apr 21  2016 download
drwxr-x---  25 USERNAME  USERNAME     12288 Sep 21 18:49 files
lftp USERNAME@some.server:/> cd files
lftp USERNAME@some.server:/files> get something.mkv -o /storage/hdd/tv/
`something.mkv' at 231331800 (35%) 10.52M/s eta:38s [Receiving data]
```

#### Multiline RegEx replace

<https://unix.stackexchange.com/a/26289>

Original file:

``` json
{
    "name": "some",
    "version": "1.2.3",
    "description": "Some thing",
    "homepage": "https://example.com/",
    "dependencies":
    [
        "png",
        "proj",
        "rapidxml"
    ],
    "overrides":
    [
        {
            "name": "png",
            "version": "1.6.38"
        },
        {
            "name": "proj",
            "version": "7.2.1"
        },
        {
            "name": "rapidxml",
            "version": "1.13.0"
        }
    ]
}
```

Replacement command:

``` sh
$ perl -0777 -i.original -pe 's/{\s*"name":\s*"proj",\s*"version":\s*"7\.2\.1"\s*}/{ "name": "proj", "version": "9.3.1" }/' ./vcpkg.json
```

Result:

``` sh
$ diff ./vcpkg.json ./vcpkg.json.original
18c18,21
<         { "name": "proj", "version": "9.3.1" },
---
>         {
>             "name": "proj",
>             "version": "7.2.1"
>         },
```

In order not to create a backup copy of the original file, replace `-i.original` with just `-i`.

### Check a password for being pwned

``` sh
$ read -sp 'Password: ' pswd && echo
$ pswd_hash=$(echo -n ${pswd} | openssl sha1 -r | sed -rn 's/^([A-Fa-f0-9]{15}).*/\1/p')
$ unset pswd
$ (curl -s -XGET https://api.pwnedpasswords.com/range/${pswd_hash:0:5} | grep -i ${pswd_hash:5:10}) && echo "[FAIL] Looks like this password has been pwned" || echo "[OK] This password has not been pwned (yet)"
```

### Unpacking RPA resources from RenPy

The [RenPy](https://renpy.org/) engine stores resources in RPA files, and as no one wants to click through retarded dialogs to get to the actual media, one would likely prefer to just extract them and watch as regular videos:

``` sh
$ pip install unrpa
$ unrpa -mp ./_extracted ./grils.rpa
```

### Run several scripts in parallel

Using [GNU Parallel](https://gnu.org/software/parallel/):

``` sh
$ ls -L1 .
1.sh*
2.sh*
3.sh*
4.sh*

$ nano ./1.sh
```
``` sh
#!/bin/bash

scrptName=$(basename "$0")

echo "[$(date +%Y-%m-%d_%H-%M-%S)][$scrptName] start"

sleep 10

echo "[$(date +%Y-%m-%d_%H-%M-%S)][$scrptName] end"
```
``` sh
$ parallel -j4 --ungroup ::: \
    ./1.sh \
    ./2.sh \
    ./3.sh \
    ./4.sh
[2025-09-16_11-06-30][3.sh] start
[2025-09-16_11-06-30][2.sh] start
[2025-09-16_11-06-30][4.sh] start
[2025-09-16_11-06-30][1.sh] start
[2025-09-16_11-06-40][4.sh] end
[2025-09-16_11-06-40][1.sh] end
[2025-09-16_11-06-40][3.sh] end
[2025-09-16_11-06-40][2.sh] end
```

The `--ungroup` allows you to see stdout as it comes, otherwise it would only print after everything is done executing. But then you can't control the order, and if that matters to you, then you'd need to do it without `--ungroup` and add `-k`:

``` sh
$ parallel -j4 -k --tag ::: \
    ./1.sh \
    ./2.sh \
    ./3.sh \
    ./4.sh
./1.sh    [2025-09-16_11-09-15][1.sh] start
./1.sh    [2025-09-16_11-09-25][1.sh] end
./2.sh    [2025-09-16_11-09-15][2.sh] start
./2.sh    [2025-09-16_11-09-25][2.sh] end
./3.sh    [2025-09-16_11-09-15][3.sh] start
./3.sh    [2025-09-16_11-09-25][3.sh] end
./4.sh    [2025-09-16_11-09-15][4.sh] start
./4.sh    [2025-09-16_11-09-25][4.sh] end
```

Here the `--tag` prepends the stdout for clarity (*which doesn't work with `--ungroup`*).

### 7z

Create archive (*slower but better compression*):

``` sh
$ 7z a -t7z -m0=lzma2 -mx=9 ./some.7z ./some
```

Test archive:

``` sh
$ 7z t ./some.7z 

7-Zip 25.01 (x64) : Copyright (c) 1999-2025 Igor Pavlov : 2025-08-03
 64-bit locale=en_GB.UTF-8 Threads:4 OPEN_MAX:1024, ASM

Scanning the drive for archives:
1 file, 62507030 bytes (60 MiB)

Testing archive: ./some.7z
--
Path = ./some.7z
Type = 7z
Physical Size = 62507030
Headers Size = 9702
Method = LZMA2:28 LZMA:20 BCJ2
Solid = +
Blocks = 2

Everything is Ok

Folders: 79
Files: 677
Size:       426224672
Compressed: 62507030
```

Extract archive:

``` sh
$ 7z x ./some.7z
```

For password-protected archives you'll be prompted for it.

### exiftool

#### Information about a file grouped by tags

``` sh
$ exiftool -G1 -a -s ./some.jpg
[ExifTool]      ExifToolVersion                 : 13.55
[System]        FileName                        : some.jpg
[System]        Directory                       : .
[System]        FileSize                        : 943 kB
[System]        FileModifyDate                  : 2026:06:21 19:44:13+02:00
[System]        FileAccessDate                  : 2026:06:21 19:44:40+02:00
[System]        FileInodeChangeDate             : 2026:06:21 19:44:38+02:00
[System]        FilePermissions                 : -rw-r--r--
[File]          FileType                        : JPEG
[File]          FileTypeExtension               : jpg
[File]          MIMEType                        : image/jpeg
[File]          ExifByteOrder                   : Big-endian (Motorola, MM)
[File]          ImageWidth                      : 4032
[File]          ImageHeight                     : 3024
# ...
```

#### Remove privacy-related tags but preserve HDR-related tags

Such as if you'd like to remove GPS and camera/device information from a photo taken with iPhone:

``` sh
exiftool -gps:all= \
    -ifd0:ModifyDate= \
    -ExifIFD:DateTimeOriginal= \
    -ExifIFD:CreateDate= \
    -ExifIFD:OffsetTime*= \
    -Apple:AccelerationVector="0 0 0" \
    -Apple:FocusDistanceRange="0 0" \
    -Apple:AFMeasuredDepth=0 \
    -IFD0:Make= \
    -IFD0:Model= \
    -IFD0:Software= \
    -IFD0:HostComputer= \
    -ExifIFD:LensMake= \
    -ExifIFD:LensModel= \
    -ExifIFD:LensInfo= \
    ./1.jpg
```

To make it not create backup copy of the original file, also add `-overwrite_original`.

#### List pictures that have GPS data in their EXIF

``` sh
$ exiftool -r \
    -if '$gpslatitude' \
    -ext jpg -ext jpeg \
    -p '$directory/$filename' \
    -q -q \
    /path/to/folder/with/images/and/nested/folders/ > images-with-gps.txt
```

If you want the other way around, so get the images without GPS data, then `-if 'not $gpslatitude'`.

There is also this variant:

``` sh
$ exiftool \
    -if '$gpslatitude' \
    -filename \
    -ext jpg -ext jpeg \
    -gpslatitude -gpslongitude \
    -T \
    /path/to/folder/with/images/ > images-with-gps.txt
```

but it prints all the files, just with `-` placeholders for empty coordinates fields. Maybe it worked differently in older versions.

If you'd like to do something based on whether it finds at least one image with embedded GPS data but also ignore some folders (*no trailing slashes for those*) which are okay to contain GPS:

``` sh
#!/bin/bash

exifCheckResult=$(\
    exiftool -r \
        -if '$gpslatitude' \
        -ext jpg \
        -ext jpeg \
        -i /path/to/folder/with/images/and/nested/paris \
        -i /path/to/folder/with/images/and/nested/moon \
        -p '$directory/$filename' \
        -q -q \
        /path/to/folder/with/images/and/nested/folders/ \
        | wc -l \
        | tr -d ' ' \
    )

if [[ "$exifCheckResult" == '0' ]]; then
    echo 'No images with embedded GPS data'
    exit 0
else
    echo "There are $exifCheckResult images with embedded GPS data!"
    exit 1
fi
```

### jq

#### Modify vcpkg manifest

##### Add versions overrides

``` sh
$ cat ./vcpkg.json 
{
    "dependencies":
    [
        {
            "name": "something",
            "features": ["with-zlib"]
        }
    ]
}

$ jq --indent 4 '.overrides += [{"name": "zlib", "version": "1.3.1"}]' \
    ./vcpkg.json > ./tmp.json \
    && mv ./tmp.json ./vcpkg.json

$ cat ./vcpkg.json 
{
    "dependencies": [
        {
            "name": "something",
            "features": ["with-zlib"]
        }
    ],
    "overrides": [
        {
            "name": "zlib",
            "version": "1.3.1"
        }
    ]
}
```

It screws up the formatting, but that's okay, since this is just for some one-off temporary build.

##### Replace dependencies

``` sh
$ cat ./vcpkg.json
{
    "dependencies":
    [
        "zstd"
    ]
}

$ jq --indent 4 '.dependencies = ["brotli","zlib"]' \
    ./vcpkg.json > ./tmp.json \
    && mv ./tmp.json ./vcpkg.json

$ cat ./vcpkg.json 
{
    "dependencies": [
        "brotli",
        "zlib"
    ]
}
```

##### Replace baseline

``` sh
$ cat ./vcpkg-configuration.json 
{
    "default-registry":
    {
        "kind": "git",
        "repository": "git@github.com:retifrav/vcpkg-registry.git",
        "baseline": "b665e80869553166885b74885b6c99840f6c018b"
    },
    "registries": []
}

$ jq --indent 4 \
    --arg baseline "$(git -C ~/code/cpp/vcpkg-registry rev-parse HEAD)" \
    '."default-registry".baseline = $baseline' \
    ./vcpkg-configuration.json > ./tmp.json \
    && mv ./tmp.json ./vcpkg-configuration.json

$ cat ./vcpkg-configuration.json 
{
    "default-registry": {
        "kind": "git",
        "repository": "git@github.com:retifrav/vcpkg-registry.git",
        "baseline": "e28d8b8b64e3da7ef91ec17121a155e19048f737"
    },
    "registries": []
}
```

### Get CIDR from IP range

``` sh
$ ipcalc 62.208.97.96 - 62.208.97.127
deaggregate 62.208.97.96 - 62.208.97.127
62.208.97.96/27
```

This should also work, if you have `netmask`:

``` sh
$ netmask 62.208.97.96:62.208.97.127
```
