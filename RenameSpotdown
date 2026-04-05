import os

# This automatically uses the folder where THIS script is saved
folder = os.path.dirname(os.path.abspath(__file__))

print(f"🔍 Working in this folder: {folder}\n")

# Find every file that has "spotdown.org" (case-insensitive)
matches = [f for f in os.listdir(folder) if "spotdown.org" in f.lower()]

print(f"📋 Found {len(matches)} files with 'spotdown.org' in the name\n")

if matches:
    print("Examples of files it will fix:")
    for f in matches[:6]:          # shows first 6 so it's not too long
        print(f"   • {f}")
    if len(matches) > 6:
        print(f"   ... and {len(matches)-6} more\n")

count = 0
for filename in matches:
    # Remove _spotdown.org OR spotdown.org
    new_name = filename.replace("_spotdown.org", "").replace("spotdown.org", "")
    
    old_path = os.path.join(folder, filename)
    new_path = os.path.join(folder, new_name)
    
    # If a file with the new name already exists, add (#)
    if os.path.exists(new_path):
        base, ext = os.path.splitext(new_name)
        i = 1
        while os.path.exists(new_path):
            new_name = f"{base} ({i}){ext}"
            new_path = os.path.join(folder, new_name)
            i += 1
    
    try:
        os.rename(old_path, new_path)
        print(f"✅ Renamed: {filename}")
        print(f"   → {new_name}\n")
        count += 1
    except Exception as e:
        print(f"❌ Error with {filename}: {e}\n")

print(f"Finished! Renamed {count} files.")
input("\nPress Enter to close this shit...")
