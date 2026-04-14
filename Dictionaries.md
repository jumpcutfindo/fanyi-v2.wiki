# Introduction

Fanyi provides the ability for users to make use of custom dictionaries to override translations. When a custom dictionary is present in Fanyi, during the translation step, Fanyi will look through these dictionaries and attempt to map words to their corresponding phrases.

<img width="845" height="356" alt="image" src="https://github.com/user-attachments/assets/a38695dc-7547-4d40-8db0-ddeba918fe6d" />

_Example of custom Genshin Impact dictionary translation_


# Custom dictionaries

| Dictionary | Description | Last updated |
| :---------- | :----------- | :------------ |
| [Genshin Impact](https://github.com/user-attachments/files/26714847/genshin.json) | Contains character, place and object names from the game | 2026-04-14 |

# How to install a dictionary

1. Download a dictionary from the ones available above
2. Navigate to the Fanyi dictionary directory:
  - Windows: `%APPDATA%/fanyi/dictionaries`
  - MacOS: `~/Library/Application Support/fanyi/dictionaries`
3. Place the dictionary in that directory and reboot the application.
4. The dictionary should appear in Fanyi and be ready for use!

# Creating a dictionary

A dictionary can be created using the Fanyi interface, or by creating a valid JSON and adding it to fanyi's dictionary folder. Refer to the above example for a valid dictionary format.