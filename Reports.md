`wrktoolbox` supports generating reports. To do so, it implements two abstract classes: one to import into memory results stored previously, one to write reports for benchmark suites and outputs.

Built-in importers are offered, to read results stored by built-in stores, writing to file system in binary (pickle) and JSON. While no built-in report writer is included in `wrktoolbox`, but a dedicated package is available to [write reports to Excel files (XLSX)](https://github.com/RobertoPrevato/wrktoolbox-xlsx).

# wrktoolbox-xlsx
XLSX spreadsheet reports for [wrktoolbox](https://github.com/RobertoPrevato/wrktoolbox).

```bash
pip install wrktoolbox-xlsx
```

## Example configuration

**YAML**
```yaml
# importers read benchmarks results
importers:
  - type: json
    root_folder: data/results

# reports generation supports plugins, like benchmarks logic
plugins:
  - wrktoolboxxlsx.xlsx

# writers write reports
writers:
  - type: xlsx
    file_name: example.xlsx

```

**JSON**
```yaml
{
  "importers": [
    {
      type: "json",
      root_folder: "data/results"
    }
  ],
  
  "plugins": ["wrktoolboxxlsx.xlsx"],
  
  "writers": [
    {
      type: "xlsx",
      file_name: "example.xlsx"
    }
  ],
}

```

## Usage
```bash
wrktoolbox reports --settings configuration.yaml
```