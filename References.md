# References

## Cryptographic Misuse

- P. Gutmann, [**Lessons Learned in Implementing and Deploying Crypto Software**](http://www.usenix.org/publications/library/proceedings/sec02/gutmann.html) in *Proceedings of the 11th USENIX Security Symposium, San Francisco, CA, USA, August 5-9, 2002* (D. Boneh, eds.), 2002, pp. 315–325 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/uss/Gutmann02)]

  Best practices for cryptographic API design are suggested based on annecdotes.

- D. J. Bernstein, T. Lange, and P. Schwabe, [**The Security Impact of a New Cryptographic Library**](http://dx.doi.org/10.1007/978-3-642-33481-8_9) in *Progress in Cryptology – LATINCRYPT 2012 – 2nd International Conference on Cryptology and Information Security in Latin America, Santiago, Chile, October 7-10, 2012. Proceedings* (A. Hevia and G. Neven, eds.), 2012, pp. 159–176 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/latincrypt/BernsteinLS12)]
- M. Egele, D. Brumley, Y. Fratantonio, and C. Kruegel, [**An Empirical Study of Cryptographic Misuse in Android Applications**](http://doi.acm.org/10.1145/2508859.2516693) in *2013 ACM SIGSAC Conference on Computer and Communications Security, CCS'13, Berlin, Germany, November 4-8, 2013* (A.-R. Sadeghi, V. D. Gligor, and M. Yung, eds.), 2013, pp. 73–84 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/ccs/EgeleBFK13)]
- K. Cairns and G. Steel, **Developer-resistant Cryptography** in *A W3C/IAB Workshop on Strengthening the Internet Against Pervasive Monitoring (STRINT)*, 2014, pp. 1–4

  Motivates considering security aspects for API design, especially for cryptographic libraries.

- S. Das, V. Gopal, K. King, and A. Venkatraman, **IV=0 Security: Cryptographic Misuse of Libraries**, 2014

  They look at typical caveats in cryptographic libraries and suggest best practices for the API design of cryptographic libraries.
  They suggest to use [NaCl](http://nacl.cr.yp.to) based on their comparison.

- D. Lazar, H. Chen, X. Wang, and N. Zeldovich, [**Why Does Cryptographic Software Fail?: A Case Study and Open Problems**](http://doi.acm.org/10.1145/2637166.2637237) in *Asia-Pacific Workshop on Systems, APSys'14, Beijing, China, June 25-26, 2014*, pp. 1–7 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/apsys/LazarCWZ14)]
- Y. Li, Y. Zhang, J. Li, and D. Gu, [**iCryptoTracer: Dynamic Analysis on Misuse of Cryptography Functions in iOS Applications**](http://dx.doi.org/10.1007/978-3-319-11698-3_27) in *Network and System Security – 8th International Conference, NSS 2014, Xi'an, China, October 15-17, 2014, Proceedings* (M. H. Au, B. Carminati, and C.-C. J. Kuo, eds.), 2014, pp. 349–362 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/nss/LiZLG14)]
- S. Arzt, S. Nadi, K. Ali, E. Bodden, S. Erdweg, and M. Mezini, [**Towards Secure Integration of Cryptographic Software**](http://doi.acm.org/10.1145/2814228.2814229) in *2015 ACM International Symposium on New Ideas, New Paradigms, and Reflections on Programming and Software, Onward! 2015, Pittsburgh, PA, USA, October 25-30, 2015* (G. C. Murphy and G. L. S. Jr., eds.), 2015, pp. 1–13    [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/oopsla/ArztNABEM15)]

  The main goal of this work is to prevent misuse of cryptographic libraries.
  Developers have to chose a scenario they want to implement securely.
  The cryptographic techniques to secure the scenario then are automatically deduced and Java code is generated.

- A. Chatzikonstantinou, C. Ntantogian, G. Karopoulos, and C. Xenakis, [**Evaluation of Cryptography Usage in Android Applications**](http://dl.acm.org/citation.cfm?id=2954820) in *BICT 2015, Proceedings of the 9th EAI International Conference on Bio-inspired Information and Communications Technologies (formerly BIONETICS), New York City, United States, December 3-5, 2015* (J. Suzuki, T. Nakano, and H. Hess, eds.), 2015, pp. 83–90 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/bionetics/Chatzikonstantinou15)]

  An overview of possible caveats when using cyptographic libraries.

- B. Schneier, [**Cryptography Is Harder than It Looks**](http://dx.doi.org/10.1109/MSP.2016.7) in *IEEE Security & Privacy*, 2016, pp. 87–88 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/journals/ieeesp/Schneier16)]
- S. Nadi, S. Krüger, M. Mezini, and E. Bodden, [**Jumping Through Hoops: Why Do Java Developers Struggle with Cryptography APIs?**](http://doi.acm.org/10.1145/2884781.2884790) in *Proceedings of the 38th International Conference on Software Engineering, ICSE 2016, Austin, TX, USA, May 14-22, 2016* (L. K. Dillon, W. Visser, and L. Williams, eds.), 2016, pp. 935–946 [[BibTeX](http://dblp.uni-trier.de/rec/bibtex/conf/icse/NadiKMB16)]
