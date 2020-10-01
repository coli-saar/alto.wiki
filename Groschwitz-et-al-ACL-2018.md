# AMR dependency parsing with a typed semantic algebra (Groschwitz et al ACL 2018) #

**IMPORTANT:** This page is out of date since the code moved from BitBucket to GitHub; most of the links are broken and some data got lost. If you are interested in AM dependency parsing for AMR, have a look at our [am-parser](https://github.com/coli-saar/am-parser) repository, which is a reimplementation and extension of the Groschwitz et al 2018 parser. If you want to replicate the results of Groschwitz et al 2018 exactly, please get in touch with [Jonas Groschwitz](https://github.com/jgroschwitz) or [Meaghan Fowlie](https://github.com/megodoonch)

**--Everything below is kept mostly for internal/historic reasons--**

This is the code used in [AMR Dependency Parsing with a Typed Semantic Algebra](https://aclanthology.coli.uni-saarland.de/papers/P18-1170/p18-1170) by Groschwitz et al.,  ACL 2018.
Usage instructions, documentation, and links to pre-/postprocessing code will be provided in the coming weeks.
You can find the [slides](https://bitbucket.org/tclup/amr-dependency/downloads/groschwitz-acl2018-slides.pdf) from the ACL presentation in the [downloads section](https://bitbucket.org/tclup/amr-dependency/downloads/).

# Usage

There are two ways to get our system working, and each has a different license. The first is the quick start method, and because it includes a bunch of other people's code, it's under a GPL license. The second is to compile the Jar file from source, and to get your own WordNet and Stanford parser, POS tagger, and NER. Maven will get all the dependencies locally on your machine, so this is distributed under an MIT license. 

## Tiny toy example

You can run a tiny toy example as follows:

Download the zipfile https://bitbucket.org/tclup/amr-dependency-test/downloads/amr-dependency-quickstart.zip and unzip it.
In a terminal, change directories into the unzipped directory, and run:



```bash
cd scripts
bash example.sh
```

You will find the results in `example/results/<today's date and time>/`. 

If you have already pre-processed the corpora and just want to train and evaluate, run

```bash
cd scripts
bash example-train-eval.sh
```

You will find the results in `example/results/<today's date and time>/`. 




## Quick start guide

The quick start version includes a Jar file with dependencies which are under a GPL license, and parts of WordNet and some Standford NLP files. We therefore release this under a GPL license as well. If you want to be able to have an MIT license for our work, you'll want to use the other version.

Download the zipfile https://bitbucket.org/tclup/amr-dependency-test/downloads/amr-dependency-quickstart.zip and unzip it.
In a terminal, change directories into the unzipped directory.

It is in here that you will make a directory `<my-corpus>` for the corpus you're using. An example is included in the folder `example/`. In `<my-corpus>` you should have a directory called `corpus` containing directories `training`, `dev`, and `test`, each containing one or more text files.  This is the format of the LDC AMR corpora (the LDC2015E86 dataset, for example, has its training set in multiple text files, such as `amr-release-2.0-amrs-training-bolt.txt`), so you just have to put your LCD AMR corpus here and name the parent `corpus`. 
In `<my-corpus>` you also need to put the initial word embeddings. Call the file `embeddings.txt`. See below for a description of the file format.

In the end, the folder structure should look like the following image. Green folders already exist in the quick start version; grey folders will be automatically created when you run the parser. If you want to use a corpus different from the given toy example, you will need to create the other folders and files.
![file_structure.jpg](https://bitbucket.org/repo/r5rjyK/images/1072176364-file_structure.jpg)

You probably want to do a quick test run with the mini-example above before you do anything with your real corpus. Once you've checked that that's running correctly, you can run the pipeline on your corpus.

### Preparing, training, and evaluating (for both set-ups)

To replicate our results, choose a subdirectory name for the output `<my-output>`, and run

```bash
bash justDoIt.sh <my-corpus> <my-output>
```

Make sure to run this from *inside* the `scripts` directory. This will preprocess the data, train the model, and evaluate both the dev and test sets. It will use non-joint training for the supertags and dependencies, and if after trying to parse the corpus for N hours there are any unparsed graphs, it will replace them with single-node dummy graphs. Note that this will run on the CPU; see instructions below on how to make the neural network code run on a GPU.

The script that will allow you to control just about everything is `everything.sh`. To see your options, run it with the `-h` option to bring up the help menu:

```console

yourcomputer:scripts you$ bash everything.sh -h
Everything from preprocessing through evaluation. 

 Required arguments: 
 
	 -m main directory where corpus lives 
	 -s subdirectory of maindir/results/ where the action takes place 
options: 
	 -j joint training (flag; default false) 
	 -f final run: include test corpus in eval (flag; default false) 
	 -p parser (projective-parser (default), mixed, or jamr-style) 
	 -t tags (default tags) 
	 -e edges (default edges) 
	 -g string algebra (StringAlgebra (default), TupleAlgebra, or StringWrapAlgebra) 
	 -u check for unparsed graphs 
	 -x don't rerun the preprocessing (only use if you have the preprocessing done) 
	 -b number of batches (default 50) 
	 -n number of epochs (default 50) 
	 -c config file suffix, not including hyphen. eg with joint training, -c "mine" uses configJoint-mine.yaml. (default "", yielding eg configJoint.yaml) 
	 -l learning rate (default 0.004) 
	 -y suffix for docker-train yml files, not including hyphen. eg with joint training, -y "mine" uses docker-joint-train-mine.yml. (default "", yielding eg docker-joint-train.yml)
	 -h bring up this menu

```

You only need to preprocess the corpora once. Once you have, you should always call `everything.sh` with the `-x` option to avoid wasting time reprocessing it. 

All the defaults in `everything.sh` are the ones we used: if you don't use the option, it'll automatically use our value. 



### Changing the docker files (-c and -y options)

If you change the docker config files, save them with a suffix and use the `-c` option to call the right config files. For example, if you change `configTags.yaml` then save it as, eg, `configTags-changed.yaml`, and use the option `-c changed`. If you're doing non-joint training, you'll also have the save a version of the edges config file with the same suffix: `configEdges-changed.yaml`, even if you didn't change it.

If you change the docker training files, save them with a suffix and use the `-y` option to call the right config files. For example, if you change `docker-tags-train.yml` and then save it as, eg `docker-tags-train-changed.yml`, then use the option `-y changed`. If you're doing non-joint training, you'll also have to save a version of the edges training file with the same suffix: `docker-edges-train-changed.yml`, even if you didn't change it.

If you change the other docker files (eg `docker-tags-predict.yml`) and give them a different name, then you need to change them in the bash script `train-eval-exp.sh` at the top of the file.

The output will appear in `<my-corpus>/results/<my-output>/`. In this directory you will also find a file `varLog` with a record of all the parameters (such as learning rate) and the environmental variable settings. 



## MIT Licensed Version Guide ##

1. Download  the zipfile https://bitbucket.org/tclup/amr-dependency-test/downloads/amr-dependency.zip and unzip it.
2. Get Alto: download the source code for Alto from https://bitbucket.org/tclup/alto/src/default/ and compile it with Maven
2. Put the Alto jar file `alto-2.3-SNAPSHOT-jar-with-dependencies.jar` in `amr-dependency`
2. Get all these **Resources:** 

    * **Stanford POS** tagger `english-bidirectional-distsim.tagger`: to get this file, visit [https://nlp.stanford.edu/software/tagger.html](https://nlp.stanford.edu/software/tagger.html#Download), download the English POS tagger, unzip it, and get the file from `models/` 
    * **Stanford NER** tagger `english.conll.4class.distsim.crf.ser.gz`: to get this file, visit [https://nlp.stanford.edu/software/CRF-NER.html](https://nlp.stanford.edu/software/CRF-NER.html#Download) and download the NER. Unzip it and get the file from `classifiers/`
    * **Stanford parser** PCFG englishPCFG.txt: to get this file, visit [https://nlp.stanford.edu/software/lex-parser.html](https://nlp.stanford.edu/software/lex-parser.html), download the parser, and follow [https://nlp.stanford.edu/software/parser-faq.html#models](https://nlp.stanford.edu/software/parser-faq.html#models) FAQ 40 to generate the text file
    * **Wordnet** `dict/` folder: to get WordNet, go to [https://wordnet.princeton.edu/download/current-version](https://wordnet.princeton.edu/download/current-version) and download the latest version (we used 3.0). 


2. Put these resources in `amr-dependency/data/`

    * the POS tagger file `english-bidirectional-distsim.tagger`
    * the NER file `english.conll.4class.distsim.crf.ser.gz`
    * the PCFG text file `englishPCFG.txt`
    * a subdirectory called `wordnet` with the `dict/` directory from your WordNet. (i.e. `data/wordnet/dict/`)


2. Add a corpus (You can look at the mini-example directory `example` to see an example of the struture):

    * make a subdirectory of `amr-dependency` for your work with this corpus, we'll call it `<my-corpus>`, and give it a subdirectory called `corpus`
    * Put (symbolic links to) the `training`, `dev`, and `test` folders of your corpus `<my-corpus>/corpus`
    * **Put `embeddings.txt` in `<my-corpus>`**

2. To test your set-up, run the mini-example by changing into the `scripts` directory and running `bash example.sh`. You will find the results in `example/results/<today's date and time>/`. 

2. To prepare the real data, train the model, and evaluate it, see the quickstart guide.

# The Pipeline #

## Preprocessing ##

`everything.sh` runs this part of the pipeline, but if you just want to prepare the corpora, follow these steps:

You should have the AMR corpora you want downloaded, and they should have subdirectories called `training`, `dev,` and `test` (this is e.g. the case in the LDC corpora in the subfolder `data/amrs/split/`). We will call the absolute path to the parent of `training`, `dev,` and `test` `<path-to-corpus>`.

You should also have a directory, we'll call it `amr-dependency`, containing the Alto jar file `alto-2.3-SNAPSHOT-jar-with-dependencies.jar`, and with a subdirectory eg `scripts` containing `prepareACL2018data.sh`


(1) **Resources:** 

These files are all in the quick-start zip file at https://bitbucket.org/tclup/amr-dependency-test/downloads/amr-dependency-quickstart.zip. If you're getting your own, here's how to find them.

You should have:

* **Stanford POS** tagger `english-bidirectional-distsim.tagger`: to get this file, visit [https://nlp.stanford.edu/software/tagger.html](https://nlp.stanford.edu/software/tagger.html#Download), download the English POS tagger, unzip it, and get the file from `models/` 
* **Stanford NER** tagger `english.conll.4class.distsim.crf.ser.gz`: to get this file, visit [https://nlp.stanford.edu/software/CRF-NER.html](https://nlp.stanford.edu/software/CRF-NER.html#Download) and download the NER. Unzip it and get the file from `classifiers/`
* **Stanford parser** PCFG englishPCFG.txt: to get this file, visit [https://nlp.stanford.edu/software/lex-parser.html](https://nlp.stanford.edu/software/lex-parser.html), download the parser, and follow [https://nlp.stanford.edu/software/parser-faq.html#models](https://nlp.stanford.edu/software/parser-faq.html#models) FAQ 40 to generate the text file
* **Wordnet** `dict/` folder: to get WordNet, go to [https://wordnet.princeton.edu/download/current-version](https://wordnet.princeton.edu/download/current-version) and download the latest version (we used 3.0). 

(2) Make sure you have a subdirectory of `amr-dependency` called `data` and put (symbolic links to):

* the POS tagger file `english-bidirectional-distsim.tagger`
* the NER file `english.conll.4class.distsim.crf.ser.gz`
* the PCFG text file `englishPCFG.txt`
* a subdirectory called `wordnet` with the `dict/` directory from your WordNet. (i.e. `data/wordnet/dict/`)

`ls data/` should look like this:

```console
your-computer:amr-dependency you$ ls data
english-bidirectional-distsim.tagger	englishPCFG.txt
english.conll.4class.distsim.crf.ser.gz	wordnet
```

Optionally, you can instead change these locations in `prepareACL2018data.sh`, parameters `posTagger, nerTagger, PCFG, wordnet`.

(3) (Optional) **Check the built-in parameters in the bash script:** You might want to look at `prepareACL2018data.sh` and make sure you're happy with the number of threads it'll try to use (default `threads=50`), the memory limit (default `memLimit=600G`), how long it'll keep trying to train before stopping (default `trainMinuteLimit=600`), and how long it'll keep trying to parse the dev set (default `devMinuteLimit=20`)

(4) **Run prepareACL2018data.sh**

* Open a terminal and `cd` to `amr-dependency/scripts`
* type 

```bash prepareACL2018data.sh <path-to-corpus> <path-to-output-folder>```

Where `<path-to-corpus>` is where you put your corpora and `<path-to-output-folder>` is where you want to put all the output of everything we're going to do. (The scripts we provide for the rest of the pipeline will assume you have a subfolder of `amr-dependency` named for your corpus, eg `littleprince`, and the output of this preprocessing in a folder called `data`, so you might want to use eg `littleprince/data` for your output folder.)

This should print little messages like `copying training alto corpus to baseline location`, and will end with `everything is in <path-to-output-folder>`. Error messages are piped to `<path-to-output-folder>/preprocessLog`.

## Training ##

Network training is done in Docker.
You can train on the GPU or CPU. The docker files are for CPU, but you can convert them to GPU docker files with, for example, `nvidia-docker-compose`. Make sure the resulting file have the same names as the originals **(?)**

There is currently no bash script that runs only training. If you want to train only, yoou can comment out parts of `train-eval-exp.sh` and run that.

## Predicting ##

The predictions of the network for the corpora is done in Docker. You can train on the GPU or CPU. The docker files are for CPU, but you can convert them to GPU docker files with, for example, `nvidia-docker-compose`. Make sure the resulting file have the same names as the originals **(?)**

There's currently no bash file that just predicts.

## Evaluating ##

`evaluate.sh` runs all three evaluation steps. Run `bash evaluate.sh -h` to pull up the help menu and find out what parameters to give it.

### Decoding ###

The default parser is the projective parser. The second parser in the paper, the Fixed-Tree Parser, isn't currently in this repository. You can run it by itself with `projective.sh`, but you need to look inside the file to see what arguments to give it.

### Relabeling ###

`relabel.sh` relabels the delexicalised graphs with the predicted labels from the network. 

### Smatch score calculation ###

`smatch.sh` compares the predicted graphs to the gold graphs for each corpus and reports the Smatch score. The results are store in a file called `smatch.txt` inside the deepest directories of each branch, eg `amr-dependency/example/results/<today's date>/parser_out/projective-parser/dev/non-joint/smatch.txt` has the smatch score for the dev set of the mini-example from the run I did today with non-joint training.


# File descriptions #

* A description of the files produced by the preprocessing pipeline can be found [here](https://bitbucket.org/tclup/alto/wiki/Data%20format%20of%20the%20Alto%20AMR%20pre-processor%20and%20aligner).
* Embeddings: The embeddings file should be in the [GloVe](https://nlp.stanford.edu/projects/glove/) format, i.e. one word per line, each line containing the word and then all vector entries, all separated with single spaces. See the quick start guide above for exact placement of the file (a more flexible placement of the file is planned in the future). The embeddings file for the toy example is included.

# Running on GPU #

Our code supports using a single GPU for training, but above setup with docker runs on CPU. How to enable GPU support for docker (or how to do it if you choose not to run docker) may depend on your system setup. On the coli servers in Saarbrucken, we use [nvidia-docker-compose](https://github.com/eywalker/nvidia-docker-compose).

# Acknowledgements

Credit goes to Stefan Gruenewald for providing the foundation for this code.