### Tester1: Radhu Ladani
### OS: Windows 10
### Date: 19th April 2021
#### search_lib.py
- Download PAPERS into PROJECTS , find SECTIONS and index with (DICTIONARIES) into a searchable KNOWLEDGEBASE and analyse for new INSIGHTS.

   - The scheme is:
````
search SECTIONS in PROJECTS with (DICTIONARIES and/or PATTERNS) with (DISPLAY and/or ANALYSIS) options
````
- General code syntax: `python search_lib.py --dict --sect --proj`
   - `--dict` gives main core dictionaries **['activity', 'country', 'disease', 'compound', 'plant', 'plant_genus', 'organization', 'plant_compound', 'plant_part', 'invasive_plant']**

   - `--sect` to extract only the sections of interest **['abstract', 'acknowledge', 'affiliation', 'author', 'background', 'discussion', 'empty', 'ethics', 'fig_caption', 'front', 'introduction', 'jrnl_title', 'keyword', 'method', 'material', 'octree', 'pdfimage', 'pub_date', 'publisher', 'reference', 'results', 'results', 'sections', 'svg', 'table', 'title', 'word']**

   - `--proj` gives number of hardcoded corpora / projects including **['liion10', 'ffml20', 'oil26', 'oil186', 'cct', 'disease', 'diffprot' 'worc_synth', 'worc_explosion', 'activity', 'hydrodistil', 'invasive', 'plantpart']**

#### Running Search_lib(pyami) in commandline 
- Open `search_lib` file at specific path to my case: `C:\Users\DELL\Radhu\openDiagram\physchem\python` om command line.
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




  

