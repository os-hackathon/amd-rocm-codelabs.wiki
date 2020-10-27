# 1. Draft
All Codelabs begin their life in Google Docs. Codelabs are written in Google Docs following the [Codelabs formatting guidelines](https://github.com/googlecodelabs/tools/blob/master/FORMAT-GUIDE.md). 

# 2. Request View Access to the Google Docs
Use the [AMD ROCm Codelab Developer signup form](https://docs.google.com/forms/d/e/1FAIpQLSeIDbLse_tSHJFPb7Fo4M0pPJgoUHRTFnU4o-CNzEPTp_ohbw/viewform?usp=sf_link) to request access to the Google Docs. Indicate that you would like to contribute new codelabs.

# 3. Grant View Access to your Google Docs
On your Google Doc Codelab, grant Viewer access to amd-rocm-codelabs@fluidnumerics.com.

# 4. Clone/Fork this repository
To stage your codelab for review from the Codelab Developer Team, you can clone this repository and create a new branch. Alternatively, you can fork this repository and work there.

# 5. Add your codelab
On your local repository, open the [docs.json](https://github.com/os-hackathon/amd-rocm-codelabs/blob/master/docs.json) file and add a new `docs` block.
* `title` - The title of your codelab
* `gdoc_id` - The Google Doc ID of your codelab
* `author` - Your first and last name
* `author_affiliation` - What organization you are affiliated with
* `description` - A one to two sentence description of your codelab.
* `codes` - A list of URLs pointing to example source code that should accompany this codelab
* `subdirectory` - The static website path to your codelab. Your codelab will appear at `https://fluid-amd-codelabs.web.app/$subdirectory`

When ready, you can run `python3 ./gen_docs.py` from the root directory of this amd-rocm-codelabs repository. To view your codelab, you can locally serve using `firebase serve`.

# 6. Open a pull request
When you are ready for review and feedback on your draft, [open a pull request](https://github.com/os-hackathon/amd-rocm-codelabs/compare). Use the title of your codelab in the title of the pull request. Use the description of your codelab in the description of the pull request.
