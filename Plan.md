# Goals 
* Want to create a 3d pipeline using PowerShell. 
* Cross-platform: work on Windows, Linux, and Mac. 
* Set of small commands that follow PowerShell Verb-Noun convention.
* Should be performant: fast loading of files, fast computation

# Plan
* Load file into memory
    * Use existing **Get-Content**
* Convert from data in memory to custom PSObjects
    * 3d
        * **ConvertFrom-Ply**
        * **ConvertFrom-Obj**
        * **ConvertFrom-Fbx**
        * **ConvertFrom-Gltf**
        * **ConvertFrom-Alembic**
        * **ConvertFrom-Collada**
    * 2d
        * **ConvertFrom-Png**
        * **ConvertFrom-Jpeg**
        * **ConvertFrom-Openexr**
        * **ConvertFrom-Gif**
        * **ConvertFrom-Mp4**
        * **ConvertFrom-Avi**
        * **ConvertFrom-Mpeg**
    * Audio
        * **ConvertFrom-Wav**
* Create new basic types
    * **New-Matrix**
    * **New-Vector**
    * **New-Point**
    * **New-Face**
    * **New-Edge**
    * **New-Normal**
    * **New-Color**
    * **New-Image**
    * **New-Sound**
* Create composite objects
    * **New-Sphere**
    * **New-Cube**
    * **New-Circle**
    * **New-Square**
* Create new test objects (from https://en.wikipedia.org/wiki/List_of_common_3D_test_models)
    * **New-UtahTeapot**
    * **New-StanfordBunny**
    * **New-VwBug**


* Save memory to file
    * Use existing Set-Content


# MVP

