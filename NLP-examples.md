Some examples of NLP with some translations to narsese. Note that there are usually many ways to translate a given natural language phrase or sentence to narsese statements. Note also that the TV is omitted for simplicity. A translation process to narsese may assign the tv of sentences depending on the certainty of the correctness of the translation from natural language.<br />
Note further that a NLP translation should be possible in both direction, that is from natural language to narsese and back.

# 
// tom has pointy ears and tom is human.<br />
// tom has pointy ears and he is human.<br />
// tom has pointy ears and is human.<br />
`<((has /1 ([pointy] & ears)) & {tom}) --> human>.`<br />
<br />
<br />
// tim and tom think that they need help<br />
`<(({tim} & {tom}) * <(({tim} & {tom})*help) --> need>) --> reasons>.`<br />