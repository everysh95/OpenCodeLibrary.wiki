##Algorithm Overview
This encryption system algorithm is obtained by utilizing the fact that a set of code word whose minimum Hamming distance is N can correct N bit errors.
##Encryption Algorithm

1. Create a set of code word whose minimum Hamming distance is N.
1. The set of code word encode the target clear text.
1. The encoded code add random noise.
1. If The target clear text equals what The set of code word decode,encryption successful.

##Decryption Algorithm

1. The set of code word decode cipher text.