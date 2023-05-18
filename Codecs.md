You can use the classes of the package [de.up.ling.irtg.codec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/package-summary.html) to read and write various objects from and to a variety of file formats. An *input codec* will read a string representation of some object from a file (or some other input stream) and return the object, whereas an *output codec* will encode an object as a string representation and write it to a file (or some other output stream).

You can convert an entire corpus from one codec format to another using the [CodecConverter](https://github.com/coli-saar/alto/blob/master/src/main/java/de/up/ling/irtg/script/CodecConverter.java) script.

You can add your own input and output codecs to Alto by extending the abstract base classes [InputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/InputCodec.html) and [OutputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/OutputCodec.html), respectively, and putting your classes on the classpath.

For reference, here are the codecs that are currently defined in Alto. Each line lists the class defining the codec, the kind of object that this codec will encode or decode, and a short description.


## Input codecs ##

| Codec class | Object type | Description |
|-------------|-------------|-------------|
| [IrtgInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/IrtgInputCodec.html) | [InterpretedTreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/InterpretedTreeAutomaton.html) | Standard input codec for IRTGs
| [PcfgIrtgInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/PcfgIrtgInputCodec.html) | [InterpretedTreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/InterpretedTreeAutomaton.html) | Reads a PCFG as an IRTG
| [NltkPcfgInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/NltkPcfgInputCodec.html) | [InterpretedTreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/InterpretedTreeAutomaton.html) | Reads a PCFG in [NLTK format](https://www.cs.bgu.ac.il/~elhadad/nlp16/NLTK-PCFG.html) as an IRTG
| [BolinasHrgInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/BolinasHrgInputCodec.html) | [InterpretedTreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/InterpretedTreeAutomaton.html) | Reads HRG grammars for the [Bolinas](http://www.isi.edu/publications/licensed-sw/bolinas/) parser as IRTGs
| [TemplateIrtgInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/TemplateIrtgInputCodec.html) | [TemplateInterpretedTreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/TemplateInterpretedTreeAutomaton.html) | Template IRTG
| [TreeAutomatonInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/TreeAutomatonInputCodec.html) | [TreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/automata/TreeAutomaton.html) | Standard input codec for tree automata
| [TiburonTreeAutomatonInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/TiburonTreeAutomatonInputCodec.html) | [TreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/automata/TreeAutomaton.html) | Reads a tree automaton in [Tiburon](http://www.isi.edu/licensed-sw/tiburon/) format
| [BottomUpTreeAutomatonInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/BottomUpTreeAutomatonInputCodec.html) | [TreeAutomaton](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/automata/TreeAutomaton.html) | Reads bottom-up tree automata (Hanneforth style)
| [IsiAmrInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/IsiAmrInputCodec.html) | [SGraph](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/algebra/graph/SGraph.html) | Reads graphs in the [ISI AMR-Bank](http://amr.isi.edu/) format
| [PtbTreeInputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/PtbTreeInputCodec.html) | [Tree](https://javadoc.jitpack.io/com/github/coli-saar/basics/-SNAPSHOT/javadoc/de/up/ling/tree/Tree.html) | Reads trees in Penn Treebank format


## Output codecs ##

There are fewer output codecs than input codecs, because many classes (such as InterpretedTreeAutomaton and TreeAutomaton) simply have toString methods that Alto calls to generate string representations for such objects. Furthermore, most input codecs convert grammars of various formalisms into IRTGs, and this is much easier than converting IRTGs back into the other formalisms. The output codecs below are mostly useful when several useful string representations are available for the same class of objects.

Note that you can right-click on any value in the Alto GUI (i.e., the contents of the "value" panel in the derivation view) to display a context menu which lets you copy a string representation of that value to the clipboard. The context menu will contain all output codecs that are suitable for the type of that value.

| Codec class | Object type | Description |
|-------------|-------------|-------------|
| [BolinasGraphOutputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/BolinasGraphOutputCodec.html) | [SGraph](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/algebra/graph/SGraph.html) | Writes graphs in a format that [Bolinas](http://www.isi.edu/publications/licensed-sw/bolinas/) can read
| [SgraphAmrOutputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/SgraphAmrOutputCodec.html) | [SGraph](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/algebra/graph/SGraph.html) | Writes graphs in the [ISI AMR-Bank](http://amr.isi.edu/) format
| [TikzSgraphOutputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/TikzSgraphOutputCodec.html) | [SGraph](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/algebra/graph/SGraph.html) | Encodes graphs as Latex graph-drawing code
| [TikzQtreeOutputCodec](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/de/up/ling/irtg/codec/TikzQtreeOutputCodec.html) | [Tree](https://javadoc.jitpack.io/com/github/coli-saar/basics/-SNAPSHOT/javadoc/de/up/ling/tree/Tree.html) | Encodes trees as Latex tree-drawing code

