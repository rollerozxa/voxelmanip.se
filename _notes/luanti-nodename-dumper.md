---
title: Luanti node name dumper
last_modified: 2026-12-03
---

*Originally made in 2023 but republished to my website as a note.*

This PHP script dumps names of nodes present in the SQLite map database of a Luanti world. Requires the `pdo_sqlite` and `zstd` extensions to be installed and enabled in PHP.

<!--more-->

## Usage
Pass the path to a SQLite database as an argument.

```bash
php luanti-nodename-dumper.php /path/to/map.sqlite
```

Only supports the latest map format 29 (5.5.0+), if you have an older map then make sure it is fully upgraded by running `--recompress` on it. The script will most likely blow up in your face if the map database contains blocks in older versions.

## Code

```php
#!/usr/bin/php
<?php
if ($argc != 2) {
	printf("Invalid arguments.\n");
	printf("Usage: %s <SQLite file>\n", $argv[0]);
	return;
}

$sql = new PDO("sqlite:".$argv[1]);

$nodenames = [];

$blocks = $sql->prepare("SELECT pos, data FROM blocks");
$blocks->execute();

$totalblocks = $sql->prepare("SELECT COUNT(*) FROM blocks");
$totalblocks->execute();
$totalblocks = $totalblocks->fetchColumn();

$i = 0;

while ($block = $blocks->fetch()) {
	$data = zstd_uncompress(substr($block['data'], 1));

	$offset = 8; // header, above node id mapping

	$count = unpack('n', $data, $offset)[1]; // read node id mapping length
	$offset += 2;

	for ($j=0; $j < $count; $j++) {
		$offset += 2; // node id mapping ID
		$namelen = unpack('n', $data, $offset)[1]; // node id mapping name length
		$offset += 2;
		$name = substr($data, $offset, $namelen); // node id mapping name
		$offset += $namelen;

		if (!isset($nodenames[$name]))
			$nodenames[$name] = true;
	}

	$i++;
	if ($i % 500 == 0)
		printf("%d/%d blocks processed - %1.3f%%\n", $i, $totalblocks, (($i/$totalblocks)*100));
}

print_r($nodenames);
```
