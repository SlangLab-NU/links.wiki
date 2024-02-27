# G2P
G2P https://github.com/roedoejet/g2p is a project to map Grapheme-to-Phoneme. To achieve this, we need both lexicon and finite state transducer(FST). Lexicon can be viewed as a dictionary, while FST can be viewed as rules. There seems no direct way to transfer back from P2G in current tool. 

There are several different ways for G2P, including Convolutional Neural Network(CNN)[3], finite state transducer(FST), Transformers[4].

# P2G
There are at least two issues. First, you can't disambiguate the pronunciation of homographs, words which have multiple pronunciations. Second, you can't check if the word is not in the dictionary [2].

# Naive Option: CMUdict reverse Mapping
CMUdict (the Carnegie Mellon Pronouncing Dictionary) is a free pronouncing dictionary of English, suitable for uses in speech technology and is maintained by the Speech Group in the School of Computer Science at Carnegie Mellon University.


CMUdict can be found at https://github.com/cmusphinx/cmudict
 A tradicitional ASR process is as follows:

Input Processing: Extract acoustic features from the speech signal, such as MFCCs.

Acoustic Model: Use an acoustic model to map acoustic features to a sequence of phonemes.

Dictionary (CMUDict): The dictionary is used to map the phoneme sequence back to words. Entries in CMUDict provide the word and its corresponding phoneme sequence.

Language Model: Finally, a language model may be used to further optimize or correct the final textual output based on the context of the words.





# Option: CMUSphinx Based: g2p-seq2seq
https://github.com/cmusphinx/g2p-seq2seq This tool does Grapheme-to-Phoneme (G2P) conversion using transformer model from tensor2tensor toolkit [1]. A lot of approaches in sequence modeling and transduction problems use recurrent neural networks. But, transformer model architecture eschews recurrence and instead relies entirely on an attention mechanism to draw global dependencies between input and output

Documentation:
https://cmusphinx.github.io/wiki/tutorialdict/#using-g2p-seq2seq-to-extend-the-dictionary

## Solving inverse problem
```
 "--p2g" - Run the program in a phoneme-to-grapheme conversion mode.
```

## Program Entry Point
```
    entry_points={
        'console_scripts': [
            'g2p-seq2seq=g2p_seq2seq.app:main',
        ],
    },
```

## Dependency Install
Code is not maintained, cause dependency issue because of deprecated API https://github.com/tensorflow/tensorflow/issues/30794 
https://github.com/cmusphinx/g2p-seq2seq/issues/179

Use Python 3.7 to install tensorflow 1.14 and mock, use Conda for non-root access

```
conda create --name p2g python=3.7
conda activate p2g
python setup.py install


module load gcc/9.2.0 
module load glibc/2.27

pip install bz2file flask future gevent google-api-python-client gunicorn gym oauth2client requests tensorflow==1.13.1 tensor2tensor==1.6.6 h5py pkgconfig Cython
pip install protobuf==3.20.*

python setup.py test
```

Run Interactive mode
g2p-seq2seq --interactive --model_dir g2p-seq2seq-model-6.2-cmudict-nostres

Train customize


## Drawback
One word each line, one word at a time

Some problem with CMUSphix Repo:
The Inverse looks not correct. I used their same pretrained model for conversion:
Input is Hello
Output is:
Then I put it back its not hello:

I think their pretrained model is not reversible to original word ‘Hello’
It also occurs to my custom trained model
The pretrained model is not revertable.

# Option: roedoejet/g2p CSV reverse operation

Writing mapping files
Mapping files are written as either CSV or JSON files.

This mapping describes two rules; a -> b and c -> d.
```
a,b
c,d
```
This mapping describes two rules; a -> b / c _ d1 and a -> e
```
a,b,c,d
a,e
```

To Inverse p2g, we can reverse the rule
```
b,a
d,c

b,a,c,d
e,a
```

## Proposed method: 
swap two columns
Use `g2p update` to update mapping





# Related Repo
https://github.com/nappaillav/phoneme2word (based on matlab, open source software Ocatave can run .m file)
# Reference

[1] B. Hauer, A. A. Habibi, Y. Luan, A. Mallik, and G. Kondrak, “Low-Resource G2P and P2G Conversion with Synthetic Training Data,” in Proceedings of the 17th SIGMORPHON Workshop on Computational Research in Phonetics, Phonology, and Morphology, G. Nicolai, K. Gorman, and R. Cotterell, Eds., Online: Association for Computational Linguistics, Jul. 2020, pp. 117–122. doi: 10.18653/v1/2020.sigmorphon-1.12.

[2] https://github.com/Kyubyong/g2p

[3] S. Yolchuyeva, G. Németh, and B. Gyires-Tóth, “Grapheme-to-Phoneme Conversion with Convolutional Neural Networks,” Applied Sciences, vol. 9, no. 6, p. 1143, Mar. 2019, doi: 10.3390/app9061143.
[4] S. Yolchuyeva, G. Németh, and B. Gyires-Tóth, “Transformer Based Grapheme-to-Phoneme Conversion,” in Interspeech 2019, ISCA, Sep. 2019, pp. 2095–2099. doi: 10.21437/Interspeech.2019-1954.



