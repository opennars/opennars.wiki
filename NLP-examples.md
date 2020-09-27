Some examples of NLP with some translations to narsese. Note that there are usually many ways to translate a given natural language phrase or sentence to narsese statements. Note also that the TV is omitted for simplicity. A translation process to narsese may assign the tv of sentences depending on the certainty of the correctness of the translation from natural language.<br />
Note further that a NLP translation should be possible in both direction, that is from natural language to narsese and back.<br />
<br />
The relations can be combined. One important point is that some term representations are not the right interpretation when relations are combined in the wrong way.

# and relation
// tom and tim are human.<br />
`<({tim} & {tom}) --> human>.`<br />
or<br />
`(<{tom} --> human> && <{tim --> human>).`<br />

# has
// tom has pointy ears and tom is human.<br />
// tom has pointy ears and he is human.<br />
// tom has pointy ears and is human.<br />
`<((has /1 ([pointy] & ears)) & {tom}) --> human>.`<br />

# think relation / need relation
// tim and tom think that they need help<br />
`<(({tim} & {tom}) * <(({tim} & {tom})*help) --> need>) --> reasons>.`<br />

# of relation
// tom likes the hair of anna<br />
`<(*,{tom},(hairOf /2 anna)) --> like>.`<br />

# is-in relationship
// francesco is programming pepper in the lab<br />
`<francesco --> (programs /1 pepper)>.`<br />
`<pepper --> (in /1 lab)>.`<br />