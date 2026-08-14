import json
import os
import re
import xml.etree.ElementTree as ET
from pathlib import Path
import zipfile


def unzip_with_index(
    zip_path: str, extract_to: str = "extracted_files"
) -> dict:
  """Unzips an archive into an output directory and assigns an index to each file.

  Returns a dictionary mapping: {index: Path(file_path)}
  """
  zip_file = Path(zip_path)
  output_dir = Path(extract_to)

  if not zip_file.exists():
    raise FileNotFoundError(f"Archive not found: {zip_path}")

  output_dir.mkdir(parents=True, exist_ok=True)
  indexed_files = {}

  with zipfile.ZipFile(zip_file, "r") as archive:
    # Filter out directories and system hidden files (e.g., __MACOSX)
    file_list = [
        f
        for f in archive.namelist()
        if not f.endswith("/") and not f.startswith("__MACOSX")
    ]

    for index, filename in enumerate(file_list, start=1):
      extracted_path = archive.extract(filename, path=output_dir)
      indexed_files[index] = Path(extracted_path)

  return indexed_files


def check_file_metadata(file_path: Path) -> dict:
  """Extracts and verifies Adobe XMP / Canva metadata from a JPEG file."""
  if not file_path.exists():
    return {"status": "Error", "message": "File not found"}

  try:
    with open(file_path, "rb") as f:
      content = f.read().decode("latin-1", errors="ignore")

    xmp_match = re.search(r"<x:xmpmeta.*?</x:xmpmeta>", content, re.DOTALL)
    if not xmp_match:
      return {"status": "Warning", "message": "No XMP block found"}

    xmp_str = xmp_match.group(0)
    namespaces = {
        "dc": "http://purl.org/dc/elements/1.1/",
        "pdf": "http://ns.adobe.com/pdf/1.3/",
        "Attrib": "http://ns.attribution.com/ads/1.0/",
    }

    root = ET.fromstring(xmp_str)
    title = root.find(".//dc:title//rdf:li", namespaces)
    author = root.find(".//pdf:Author", namespaces)
    data_node = root.find(".//Attrib:Data", namespaces)

    canva_info = {}
    if data_node is not None and data_node.text:
      try:
        canva_info = json.loads(data_node.text)
      except json.JSONDecodeError:
        pass

    return {
        "status": "Success",
        "title": title.text if title is not None else "N/A",
        "author": author.text if author is not None else "N/A",
        "canva_doc_id": canva_info.get("doc", "N/A"),
    }

  except Exception as e:
    return {"status": "Error", "message": str(e)}


def run_test(zip_filename: str):
  """Main test runner: Unzips, indexes, and checks metadata on all files."""
  print(f"=== Starting Test for: {zip_filename} ===")

  try:
    # 1. Unzip and index
    indexed_files = unzip_with_index(zip_filename)
    print(f"Successfully extracted {len(indexed_files)} file(s).\n")

    # 2. Iterate through index and check metadata
    print("--- Metadata Verification ---")
    for idx, filepath in indexed_files.items():
      meta = check_file_metadata(filepath)
      print(f"Index [{idx}]: {filepath.name}")
      print(f"  └─ Status: {meta['status']}")
      if meta["status"] == "Success":
        print(f"  └─ Title:  {meta['title']}")
        print(f"  └─ Author: {meta['author']}")
        print(f"  └─ Doc ID: {meta['canva_doc_id']}")
      else:
        print(f"  └─ Info:   {meta.get('message')}")
      print("-" * 40)

  except Exception as err:
    print(f"Test failed: {err}")


if __name__ == "__main__":
  # Change 'magazine_pages.zip' to the actual path of your ZIP archive
  TARGET_ZIP = "magazine_pages.zip"

  if Path(TARGET_ZIP).exists():
    run_test(TARGET_ZIP)
  else:
    print(f"To run the test, place your zip archive at '{TARGET_ZIP}'")
