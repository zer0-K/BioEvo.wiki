# General process

Note : all the terms here comes from biology, except (details later in the page) : 
* progtein : mix between protein and program, this is the minimal structure with semantics/purpose
* general Watson-Crick encoding (GWC-enc) : a DNA encoding useful for redundancy and mutations

DNA contains all the genes, with meta data on the genes, such as how to mutate codons when replicating.  
From DNA we can extract a gene without its metadata : this is mRNA (messenger RNA).  
From mRNA, we can build a progtein, the atomic teleonomical structure.  
And thanks to progteins we can make more complex organs or cognitive programs.  


So there are mainly two steps: 
1. DNA -> mRNA : transformation thanks to the RNAP (RNA polymerase)
2. mRNA -> progtein : transformation thanks to the ribosome  

## DNA transcription

The RNAP builds a mRNA sequence from a teleonomical ID in mainly two steps :  
* searching the corresponding gene into the genome : thanks to the transcription factors, that regulate progtein creation : a TF initiates a transcription
* transcribing the DNA into a more specific information carrier - the mRNA : thanks to general Watson-Crick encoding (GWC-enc) ; assuming the major "role" of the Watson-Crick base pairing (G/C and A/T pairing) in organic biology are (1) to carry "universal" information that can be instantiated into a concrete structure and (2) to encode redundancy in the genome to regulate mutations, we can adopt a more general framework to model it for artificial life : some GWC decoders will transcribe DNA with additional semantics (abstract structure) such as genetic redundancy into a RNA sequence with less additional semantics (less abstract structure), without redundancy for example, so that the RNA sequence built by the GWC decoder can be directly translated into a concrete structure - the progtein.  

Note : GWC encoding allow randomness to occur when transcribing DNA into mRNA ; this is not mutation - because DNA stays the same, this is rather to allow variability to occur within individual lifetime. We can see a DNA gene as an abstract class A that can be transcribed into one of the several child classes B, C or D for example. (the classes B, C and D correspond to mRNA, which is still generic but less abstract, will then be instantiated into objects b, c or d in a deterministic way)


## mRNA transcription

mRNA built by the RNAP is then processed by the ribosome so that it is translated into a non-information carrier unit (i.e. really specialized and teleonomical) - the progtein.  

Here are the details of the RNA transcription :  
Like in biology, the mRNA is hanging around and the ribosome is plugged around it at a certain place, and the protein is built over the transcription. More precisely, we have the following data at the top of the data stack :  
... , mRNA end , ribosome ptr , a1 , ... , an , progtein end , b1 , ... , bk  

Where :  
- the data stack points at the 'mRNA end' part
- mRNA end is the address of an
- the ribosome ptr is the address of the mRNA where the ribosome acts
- a1,..., an is the mRNA sequence
- the progtein end is the address of bk
- b1,..., bk is the progtein currently being built  

What happens during the transcription :  
- the ribosome ptr points at the tRNA ID to build the next amino-acid
- we apply the tRNA, that will parse the mRNA. This step has two consequences : first, it will move the ribosome ptr, and second it will add some teleonomical code (i.e. 'amino-acid', code with concrete purpose) of the progtein (i.e. appending some new b's at the end of the data stack, and increasing the progtein ptr)
- the ribosome ptr is now pointing at an instruction again, we can repeat the process untill we reach the mRNA end


There is no notable randomness during this process.  

## progteins

A progtein is an atomic teleonomical structure : 
* atomic : because it is not built from other progteins
* teleonomical : because a progtein is an adaptation
* structure : because it is not an abstract object (information carrier), it is a concrete adaptation  

A progtein can be used to create more complex structures.  
Since progteins are canonical structures they can use local variables with no worry.


## DNA transcription

DNA is located between the markers with teleonomical ID -1.
A gene is located between the start ID -51451 and the end ID -77142 : intragenic DNA. Between a stop ID and the start ID of another gene is the metagenetic DNA : intergenic DNA. Intragenomic DNA codes for progteins, and can have exons and introns (for genetic redundancy for example), while intergenomic DNA is used for controlled mutations.  

When transcription is requested, the RNAP will find the start ID followed by the wanted teleonomical ID, and will extract the sequence for transcription.