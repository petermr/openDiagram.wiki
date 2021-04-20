### Tester1: Radhu Ladani
### OS: Windows 10
### Date: 19th April 2021
#### search_lib.py
- General code syntax: `python search_lib.py --dict --sect --proj`
   - `--dict` gives main core dictionaries **['activity', 'country', 'disease', 'compound', 'plant', 'plant_genus', 'organization', 'plant_compound', 'plant_part', 'invasive_plant']**

   - `--sect` to extract only the sections of interest **['abstract', 'acknowledge', 'affiliation', 'author', 'background', 'discussion', 'empty', 'ethics', 'fig_caption', 'front', 'introduction', 'jrnl_title', 'keyword', 'method', 'material', 'octree', 'pdfimage', 'pub_date', 'publisher', 'reference', 'results', 'results', 'sections', 'svg', 'table', 'title', 'word']**

   - `--proj` gives number of hardcoded corpora / projects including **['liion10', 'ffml20', 'oil26', 'oil186', 'cct', 'disease', 'diffprot' 'worc_synth', 'worc_explosion', 'activity', 'hydrodistil', 'invasive', 'plantpart']**

#### Running Search_lib(pyami) in commandline 
- Open `search_lib` file at specific path to my case: `C:\Users\DELL\Radhu\openDiagram\physchem\python` on command line.
- Run python search_lib.py --help 
```
C:\Users\DELL\openDiagram\physchem\python>python search_lib.py --help
running search main
usage: search_lib.py [-h] [-d [DICT ...]] [-s [SECT ...]] [-p [PROJ ...]] [--patt PATT [PATT ...]] [--demo [DEMO ...]] [-l LOGLEVEL] [--plot] [--nosearch] [--maxbars [MAXBARS]]
                     [--languages LANGUAGES [LANGUAGES ...]] [--debug DEBUG [DEBUG ...]]

Search sections with dictionaries and patterns

optional arguments:
  -h, --help            show this help message and exit
  -d [DICT ...], --dict [DICT ...]
                        dictionaries to search with, empty gives list
  -s [SECT ...], --sect [SECT ...]
                        sections to search; empty gives all
  -p [PROJ ...], --proj [PROJ ...]
                        projects to search; empty will give list
  --patt PATT [PATT ...]
                        patterns to search with; regex may need quoting
  --demo [DEMO ...]     simple demos (NYI). empty gives list. May need downloading corpora
  -l LOGLEVEL, --loglevel LOGLEVEL
                        debug level (NYI)
  --plot                plot params (NYI)
  --nosearch            search (NYI)
  --maxbars [MAXBARS]   max bars on plot (NYI)
  --languages LANGUAGES [LANGUAGES ...]
                        languages (NYI)
  --debug DEBUG [DEBUG ...]
                        debugging commands , numbers, (not formalised)
```
- Run `python search_lib.py --demo` 
   - it gives no demo given, choose from `'diffprot', 'ethics', 'fig_caption', 'invasive', 'luke', 'matthew', 'plant', 'worcester', 'word'`
```
C:\Users\DELL\openDiagram\physchem\python>python search_lib.py --demo
running search main
args Namespace(dict=None, sect=None, proj=None, patt=None, demo=[], loglevel='foo', plot=True, nosearch=False, maxbars=25, languages=['en'], debug=None)
cmd sys.argv ['search_lib.py', '--demo']
interpreted from cmd arg.demo []
DEMOS
RUN DEMOS: []
no demo given, choose from  dict_keys(['diffprot', 'ethics', 'fig_caption', 'invasive', 'luke', 'matthew', 'plant', 'worcester', 'word'])
END DEMO
finished search
```
#### Example queries
1. For `activity` dictionary we are searching in the `activity corpus` (PATH:https://github.com/petermr/CEVOpen/tree/master/minicorpora/activity)

   Query code: `python search_lib.py --dict activity --sect introduction method --proj activity`
![Activity](https://user-images.githubusercontent.com/70321942/115184317-33ba1280-a0fb-11eb-995f-596ef57c6569.PNG) 

2. Searching `activity` dictionary in the `oil186 corpus` (PATH:https://github.com/petermr/CEVOpen/tree/master/searches/oil186)

   Query code: `python search_lib.py --dict activity --sect introduction  --proj oil186`
![activity(oil186)](https://user-images.githubusercontent.com/70321942/115184800-31a48380-a0fc-11eb-92e2-7834db997576.png) 

3. Searching `activity` dictionary in both corpus `oil186` and `activity` for section `METHOD`
    
   Query code: `python search_lib.py --dict activity --sect METHOD  --proj oil186 activity`
![oil186(METHOD)](https://user-images.githubusercontent.com/70321942/115185288-2a31aa00-a0fd-11eb-9c7b-5ce27c04fb15.png)
![activity_METHOD](https://user-images.githubusercontent.com/70321942/115185323-39185c80-a0fd-11eb-90c4-4252cd1072bb.png)

4. For `activity` dictionary we are searching in the `plantpart corpus` section `introduction` and `method` 
(PATH:https://github.com/petermr/CEVOpen/tree/master/minicorpora/plantpart)

   Query code: `python search_lib.py --dict activity --sect introduction METHOD --proj plantpart`
![activity(plant_part_intro)](https://user-images.githubusercontent.com/70321942/115192473-7b936680-a108-11eb-9f35-a91dab22bbf2.png)
![activity(plant_part_method)](https://user-images.githubusercontent.com/70321942/115192512-8bab4600-a108-11eb-9081-4d58e32d98bd.png)


5. For `plant_part` dictionary we are searching in the `plantpart corpus` section `introduction` and `method` (PATH:https://github.com/petermr/CEVOpen/tree/master/minicorpora/plantpart)

   Query code: `python search_lib.py --dict plant_part --sect introduction METHOD --proj plantpart`
![Plantpart(INTRO)](https://user-images.githubusercontent.com/70321942/115190501-bcd64700-a105-11eb-81ca-39b20a6f64f5.png)
![Plantpart(METHOD)](https://user-images.githubusercontent.com/70321942/115190574-dc6d6f80-a105-11eb-8e0e-102e776587af.png)

6. For `plant_compound` dictionary we are searching in the `oil186 corpus` section `introduction` and `method` (PATH:https://github.com/petermr/CEVOpen/tree/master/searches/oil186)

   Query code: `python search_lib.py --dict plant_compound --sect introduction METHOD --proj oil186`
![Plantcompound(INTRO)](https://user-images.githubusercontent.com/70321942/115191090-98c73580-a106-11eb-85cf-877dd2af0c56.png)
![Plantcompound(METHOD)](https://user-images.githubusercontent.com/70321942/115191285-d9bf4a00-a106-11eb-9325-c30bb1125d92.png)

7. For `invasive_plant` dictionary we are searching in the `invasive corpus` for section `method` (PATH:https://github.com/petermr/CEVOpen/tree/master/minicorpora/invasive)
  
   Query code: `python search_lib.py --dict invasive_plant --sect METHOD --proj invasive`
![Invasive(METHOD)](https://user-images.githubusercontent.com/70321942/115191810-8ef20200-a107-11eb-8300-523fb7a5d8c7.png)

8. Running search_lib with `--demo luke`
   
   Query code: `python search_lib.py --demo luke`
![luke1](https://user-images.githubusercontent.com/70321942/115189629-6288b680-a104-11eb-87f9-49589302c5ab.png)
![luke2](https://user-images.githubusercontent.com/70321942/115189655-6f0d0f00-a104-11eb-9eb3-7b0aff20765b.png)
![luke3](https://user-images.githubusercontent.com/70321942/115189670-792f0d80-a104-11eb-9453-15024189ba92.png)
![luke4](https://user-images.githubusercontent.com/70321942/115189699-85b36600-a104-11eb-9f8e-adaa116e89a9.png)

### Tester2: Vasant Kumar
### OS: Windows 10
### Date: 19th April 2021
####  TO use search_lib.py

- To run search_lib.py in cmd.
- Set directory in your commandline in my case it is `C:\Users\vasan\openDiagram\physchem\python`
- Now run `pyhton search_lib.py --help `
-Output
```
C:\Users\vasan\openDiagram\physchem\python>python search_lib.py --help
running search main
usage: search_lib.py [-h] [-d [DICT ...]] [-s [SECT ...]] [-p [PROJ ...]] [--patt PATT [PATT ...]] [--demo [DEMO ...]]
                     [-l LOGLEVEL] [--plot] [--nosearch] [--maxbars [MAXBARS]] [--languages LANGUAGES [LANGUAGES ...]]
                     [--debug DEBUG [DEBUG ...]]

Search sections with dictionaries and patterns

optional arguments:
  -h, --help            show this help message and exit
  -d [DICT ...], --dict [DICT ...]
                        dictionaries to search with, empty gives list
  -s [SECT ...], --sect [SECT ...]
                        sections to search; empty gives all
  -p [PROJ ...], --proj [PROJ ...]
                        projects to search; empty will give list
  --patt PATT [PATT ...]
                        patterns to search with; regex may need quoting
  --demo [DEMO ...]     simple demos (NYI). empty gives list. May need downloading corpora
  -l LOGLEVEL, --loglevel LOGLEVEL
                        debug level (NYI)
  --plot                plot params (NYI)
  --nosearch            search (NYI)
  --maxbars [MAXBARS]   max bars on plot (NYI)
  --languages LANGUAGES [LANGUAGES ...]
                        languages (NYI)
  --debug DEBUG [DEBUG ...]
                        debugging commands , numbers, (not formalised)
```
### Tested queries

1 For dictionary plant_part we are going to search in the `plantpart` corpus (PATH:https://github.com/petermr/CEVOpen/tree/master/minicorpora/plantpart)
- Run `python search_lib.py --dict plant_part --sect introduction --proj plantpart`
-  Output
```
C:\Users\vasan\openDiagram\physchem\python>python search_lib.py --dict plant_part --sect introduction --proj plantpart
running search main
args Namespace(dict=['plant_part'], sect=['introduction'], proj=['plantpart'], patt=None, demo=None, loglevel='foo', plot=True, nosearch=False, maxbars=25, languages=['en'], debug=None)
cmd sys.argv ['search_lib.py', '--dict', 'plant_part', '--sect', 'introduction', '--proj', 'plantpart']
interpreted from cmd arg.demo None
project files not available for  C:\Users\vasan\openDiagram\python\diagrams\satish\cct
project files not available for  C:\Users\vasan\openVirus\miniproject\disease\1-part
project files not available for  C:\Users\vasan\worcester\synthesis
project files not available for  C:\Users\vasan\worcester\explosion
commandline args
dicts ['plant_part'] <class 'list'>
sects ['introduction'] <class 'list'>
projs ['plantpart'] <class 'list'>
patterns None <class 'NoneType'>
args> Namespace(dict=['plant_part'], sect=['introduction'], proj=['plantpart'], patt=None, demo=None, loglevel='foo', plot=True, nosearch=False, maxbars=25, languages=['en'], debug=None)
dict_name: plant_part
***** project C:\Users\vasan\CEVOpen\minicorpora\plantpart
_DESC <class 'str'> introduction or background; looks for these words anywhere in file titles
PROJ <class 'str'> C:\Users\vasan\CEVOpen\minicorpora\plantpart
TREE <class 'str'> *
SECTS <class 'str'> **
SUBSECT <class 'str'> *introduction*
SUBSUB <class 'str'> **
FILE <class 'str'> *
SUFFIX <class 'str'> xml
glob {'_DESC': 'introduction or background; looks for these words anywhere in file titles', 'PROJ': 'C:\\Users\\vasan\\CEVOpen\\minicorpora\\plantpart', 'TREE': '*', 'SECTS': '**', 'SUBSECT': '*introduction*', 'SUBSUB': '**', 'FILE': '*', 'SUFFIX': 'xml'} => C:\Users\vasan\CEVOpen\minicorpora\plantpart/*/**/*introduction*/**/*.xml
_DESC <class 'str'> introduction or background; looks for these words anywhere in file titles
PROJ <class 'str'> C:\Users\vasan\CEVOpen\minicorpora\plantpart
TREE <class 'str'> *
SECTS <class 'str'> **
SUBSECT <class 'str'> *background*
SUBSUB <class 'str'> **
FILE <class 'str'> *
SUFFIX <class 'str'> xml
glob {'_DESC': 'introduction or background; looks for these words anywhere in file titles', 'PROJ': 'C:\\Users\\vasan\\CEVOpen\\minicorpora\\plantpart', 'TREE': '*', 'SECTS': '**', 'SUBSECT': '*background*', 'SUBSUB': '**', 'FILE': '*', 'SUFFIX': 'xml'} => C:\Users\vasan\CEVOpen\minicorpora\plantpart/*/**/*background*/**/*.xml
files 1216
***** section_files introduction 1216
file C:\Users\vasan\CEVOpen\minicorpora\plantpart\PMC7238414\sections\1_body\0_1__introduction\0_title.xml
findfont: Font family ['Helvetica'] not found. Falling back to DejaVu Sans.
findfont: Font family ['Helvetica'] not found. Falling back to DejaVu Sans.
tool: C:\Users\vasan\CEVOpen\dictionary\eoPlantPart\eoplant_part
 [('seed', 82), ('fruit', 69), ('herb', 30), ('leaf', 30), ('root', 22), ('flowering', 19), ('rhizome', 19), ('heartwood', 17), ('peel', 17), ('flower', 12), ('berry', 9), ('bark', 9), ('wood', 8), ('resin', 6), ('shoot', 5), ('trichomes', 5), ('xylem', 4), ('grass', 4), ('panicle', 4), ('calyx', 4), ('epidermis', 4), ('ovary', 3), ('petiole', 2), ('stigma', 2), ('corona', 2), ('placenta', 2)]
MOVE make_dictionary
<dictionary title='C:\Users\vasan\CEVOpen\dictionary\eoPlantPart\eoplant_part'>
  <entry term=`shoot'/>
  <entry term=`herb'/>
  <entry term=`heartwood'/>
  <entry term=`xylem'/>
  <entry term=`leaf'/>
  <entry term=`seed'/>
  <entry term=`berry'/>
  <entry term=`wood'/>
  <entry term=`root'/>
  <entry term=`resin'/>
  <entry term=`trichomes'/>
  <entry term=`fruit'/>
  <entry term=`peel'/>
  <entry term=`flowering'/>
  <entry term=`grass'/>
  <entry term=`flower'/>
  <entry term=`bark'/>
  <entry term=`rhizome'/>
  <entry term=`ovary'/>
  <entry term=`panicle'/>
  <entry term=`calyx'/>
  <entry term=`epidermis'/>
</dictionary>
finished search
```
![Figure_2](https://user-images.githubusercontent.com/78352043/115387972-f5a31880-a1f8-11eb-95ca-be1351b12c87.png)

2 Create minicorpora in your local system  by downloading 100 papers and perform `ami section`
- In my case my local minicorpora is named part1
- Run `python search_lib.py --dict plant_part --sect introduction --proj plantpart`
- Output
![Minicorpora part1](https://user-images.githubusercontent.com/78352043/115197200-599ce280-a10e-11eb-91e4-1373abdec2b2.png)

3 For dictionary `plant_part` we will search in proj `activity` by running command: `python search_lib.py --dict plant_part --sect introduction --proj activity`
- Output:
![activity](https://user-images.githubusercontent.com/78352043/115198977-4f7be380-a110-11eb-957f-33bccab423e2.png)

4 For dictionary `plant_part` we will search in proj `oil186` by running command: `python search_lib.py --dict plant_part --sect introduction --proj oil186`
- Output:
![oil186](https://user-images.githubusercontent.com/78352043/115199585-feb8ba80-a110-11eb-910a-e85866ca18d0.png)

5 For dictionary `activity` we will search in proj `plantpart` by running command: `python search_lib.py --dict activity --sect introduction --proj plantpart`
- Output:
![Dictionary activity](https://user-images.githubusercontent.com/78352043/115200422-d54c5e80-a111-11eb-9d81-3de6e7b8a788.png)

### Tester3: Kanishka Parashar
### OS: Windows 10
### Date: 19 April 2021
### run: search_lib.py in commandline
- Open search_lib.py file to the specific path in computer : C:\Users\HP PC\openDiagram\physchem\python on cmd
- run python search_lib.py --help and you will get

```
C:\Users\HP PC\openDiagram\physchem\python>python search_lib.py --help
running search main
usage: search_lib.py [-h] [-d [DICT ...]] [-s [SECT ...]] [-p [PROJ ...]] [--patt PATT [PATT ...]] [--demo [DEMO ...]]
                     [-l LOGLEVEL] [--plot] [--nosearch] [--maxbars [MAXBARS]] [--languages LANGUAGES [LANGUAGES ...]]
                     [--debug DEBUG [DEBUG ...]]

Search sections with dictionaries and patterns

optional arguments:
  -h, --help            show this help message and exit
  -d [DICT ...], --dict [DICT ...]
                        dictionaries to search with, empty gives list
  -s [SECT ...], --sect [SECT ...]
                        sections to search; empty gives all
  -p [PROJ ...], --proj [PROJ ...]
                        projects to search; empty will give list
  --patt PATT [PATT ...]
                        patterns to search with; regex may need quoting
  --demo [DEMO ...]     simple demos (NYI). empty gives list. May need downloading corpora
  -l LOGLEVEL, --loglevel LOGLEVEL
                        debug level (NYI)
  --plot                plot params (NYI)
  --nosearch            search (NYI)
  --maxbars [MAXBARS]   max bars on plot (NYI)
  --languages LANGUAGES [LANGUAGES ...]
                        languages (NYI)
  --debug DEBUG [DEBUG ...]
                        debugging commands , numbers, (not formalised)

```
- run python search_lib.py --demo and you will get
```
C:\Users\HP PC\openDiagram\physchem\python>python search_lib.py --demo
running search main
args Namespace(dict=None, sect=None, proj=None, patt=None, demo=[], loglevel='foo', plot=True, nosearch=False, maxbars=25, languages=['en'], debug=None)
cmd sys.argv ['search_lib.py', '--demo']
interpreted from cmd arg.demo []
DEMOS
RUN DEMOS: []
no demo given, choose from  dict_keys(['diffprot', 'ethics', 'fig_caption', 'invasive', 'luke', 'matthew', 'plant', 'worcester', 'word'])
END DEMO
finished search

```
- Example:
1. Running search_lib with '--demo luke'
 code: python search_lib.py --demo luke

![Figure_1](https://user-images.githubusercontent.com/77184334/115273054-b626ee80-a15c-11eb-8191-eaf4d63b2cf3.png)
![Figure_2](https://user-images.githubusercontent.com/77184334/115273219-e5d5f680-a15c-11eb-9c52-90d1591a634c.png)
![Figure_3](https://user-images.githubusercontent.com/77184334/115273320-0605b580-a15d-11eb-9d81-b6925323dd7a.png)
![Figure_4](https://user-images.githubusercontent.com/77184334/115273378-17e75880-a15d-11eb-88f0-4c4651a51b9c.png)

2. For invasive_plant dictionary we are searching in the invasive corpus for section method.
(https://github.com/petermr/CEVOpen/tree/master/minicorpora/invasive)

Code: python search_lib.py --dict invasive_plant --sect Method --proj invasive

![Figure_5](https://user-images.githubusercontent.com/77184334/115275146-1323a400-a15f-11eb-866d-fd8c411da177.png)

3. For activity dictionary- activity corpus.
(https://github.com/petermr/CEVOpen/tree/master/minicorpora/activity)

Code: python search_lib.py --dict activity --sect Introduction METHOD --proj activity

![Figure_6](https://user-images.githubusercontent.com/77184334/115277601-1b311300-a162-11eb-8f1e-394e41aedd51.png)
  
4. For activity dictionary in the oil186 corpus
(https://github.com/petermr/CEVOpen/tree/master/minicorpora/activity)

Code: python search_lib.py --dict activity --sect Introduction --proj oil186

![Figure_7](https://user-images.githubusercontent.com/77184334/115281110-4584cf80-a166-11eb-9301-0f33fc4856ca.png)
