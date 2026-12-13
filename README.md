<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="filehash -- Files carrying their own 36-byte SHA-256 header."/></picture>
</p>

<p align="center">
  <a href="#file-layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-file-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-file-layout-light.svg"/><img src="./brand/readme/nav-file-layout.svg" alt="File Layout"/></picture></a>&nbsp;
  <a href="#sample-usage"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-sample-usage.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-sample-usage-light.svg"/><img src="./brand/readme/nav-sample-usage.svg" alt="Sample Usage"/></picture></a>&nbsp;
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-license.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-license-light.svg"/><img src="./brand/readme/nav-license.svg" alt="License"/></picture></a>
</p>

<p align="center">
  <a href="#file-layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-self-describing-checksum-files.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-self-describing-checksum-files-light.svg"/><img src="./brand/readme/card-self-describing-checksum-files.svg" width="48.8%" alt="Self-Describing Checksum Files"/></picture></a>&nbsp;
  <a href="#sample-usage"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-instant-digest-on-open-close.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-instant-digest-on-open-close-light.svg"/><img src="./brand/readme/card-instant-digest-on-open-close.svg" width="48.8%" alt="Instant Digest on Open &amp; Close"/></picture></a>
</p>

---
<!-- markframe:end -->

Create and manage files with an embedded checksum header.

The filehash header holds the file checksum value based on a SHA256 of the data. The header is available immediatley after a successful filehash.Open when reading from file, and immediately after a successful filehash.Close when writing to a file.

<!-- markframe:block:sec-layout:start -->
<a id="file-layout"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-layout-light.svg"/><img src="./brand/readme/section-sec-layout.svg" width="100%" alt="01 -- File Layout"/></picture>
</p>
<!-- markframe:block:sec-layout:end -->

<!-- markframe:block:filehash-layout:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-filehash-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-filehash-layout-light.svg"/><img src="./brand/readme/diagram-filehash-layout.svg" width="100%" alt="EMBEDDED SHA-256 HEADER &amp; DATA LAYOUT -- PREFIX → SHA-256 → SUFFIX → DATA"/></picture>
</p>
<!-- markframe:block:filehash-layout:end -->

<!-- markframe:block:sec-usage:start -->
<a id="sample-usage"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-usage.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-usage-light.svg"/><img src="./brand/readme/section-sec-usage.svg" width="100%" alt="02 -- Sample Usage"/></picture>
</p>
<!-- markframe:block:sec-usage:end -->

```
var test = "test.fh"

func TestWriter() {
	fh, err := filehash.NewWriter(test)
	if err != nil {
		log.Println(err)
	}
	defer fh.Close()
	fh.Write([]byte("hello filehash"))
}

func TestReader() {
	fh, err := filehash.NewReader(test)
	if err != nil {
		log.Prinln(err)
	}
	defer fh.Close()
	var buf = make([]byte, 512)
	fh.Read(buf[:])
	log.Println(fh.Hex())
	log.Println(string(buf))
}
```

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
