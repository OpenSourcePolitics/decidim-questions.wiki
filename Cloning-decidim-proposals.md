Here's the procedure followed for 0.16 iteration.

> _this procedure can be improved for sure. Operations are split and isolated in commits.  Not sure if `git merge` algorithms prefer clean operation series (movement/rename then text remplacement) or aggregated ones (movement/rename/replace in the same commit).

## Step 1 : checking out version

```shell
git clone https://github.com/decidim/decidim -b 0.16-stable decidim-questions
cd decidim-questions
```

## Step 2 : Cleaning directories
- remove all directory except decidim-proposals
- remove all files at the root except .gitignore

--> see commit [5c80700](https://github.com/OpenSourcePolitics/decidim-questions/commit/5c807001953b7609fbae6cce2caa69177af4d003) 

## Step 3 : Renaming files & directories

### 3.1 : Renaming main module directory
```shell
git mv decidim-proposals decidim-questions
```
--> see commit [295cfce](https://github.com/OpenSourcePolitics/decidim-questions/commit/295cfce56768df379b2abc342c5e638df2a625d6) 

### 3.2 : Creating new directories
```shell
git ls-tree -dr HEAD --name-only | grep proposal
```
### 3.3 : moving files
```shell
git ls-files | grep proposal
```
### 3.4 : Deleting old directories
```shell
git ls-tree -dr HEAD --name-only | grep proposal
```

--> see [gist](https://gist.github.com/moustachu/5e37796f4c82858eef890bedca5b1884)

--> see commit [ef330ab](https://github.com/OpenSourcePolitics/decidim-questions/commit/ef330ab32fc79ad0b2c2ea0b2b9ea45c63048635) 

## Step 4 : Bulk replace text content
with built Search / Replace All from text editor (⚠️Case Sensitive)
- "Proposal" --> "Question"
- "proposal" --> "question"
- "PROPOSAL" --> "QUESTION"

> _if anyone has the sed / awk command for that one :wink: _

--> see commit [c47e068](https://github.com/OpenSourcePolitics/decidim-questions/commit/c47e06804a08fdea0574cf92eea3b89ce13e9a7a) 

## Step 5 : Moving files up the module directory
```shell
git mv decidim-questions/* ./
```

--> see commit [5e74e9b](https://github.com/OpenSourcePolitics/decidim-questions/commit/5e74e9b9dd7baf96c5d1906f326880ca55392c70) 

## Step 6 : Add missing module files from template
```shell
bundle exec decidim --component questions --external --destination_folder ../decidim-questions/
```
 
--> see commit [ff90b17](https://github.com/OpenSourcePolitics/decidim-questions/commit/ff90b178be1c4628480013c07fc87bfc0e5cebc6)  
--> see commit [fcb68c4](https://github.com/OpenSourcePolitics/decidim-questions/commit/fcb68c4d1645e3d41597afd47253186746b977a9)  

## Step 7 : Squash migrations
> This step could have been done right after Step 1 to be part of the file renaming processes. Principles remains the same.

### 7.1 : Generate a dummy test app 
```shell 
bundle exec rails test_app
```

> ⚠️ At this point, the app generation should crash around the seed part. But we only need to extract the DB schema for now.

### 7.2 : Get the full schema for Proposals tables
- Locate the Proposals related tables in the generated `./spec/decidim_dummy_app/db/schema.rb` They should be in a single pack of code.  
- Copy the code 

### 7.3 : Create the squashed migration
```shell 
rm ./db/migrate/*
bundle exec rails generate migration CreateDecidimQuestions
```

--> Paste the copied code from 7.2

--> see ()

## Step 8 : Bundle & Tests
Recreate the test app and it to fix the last qwirks.
```shell
bundle exec rails test_app
bundle exec rails spec
```

## Step 9 : Publish