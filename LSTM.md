ft: forget gate layer, the closer the sigmoid is to 0, that means forget about it, clsoer to 1 that means remember it it's probably importat that we remember it

it = input gate, decide what value we going to update
Ct = new cnadidate values that update the cell state, then scaled

ot = what parts of cell state we want to update
ht = push all values between -1 and 1 and by outpuit of sigmoid gate

![](https://www.researchgate.net/profile/Savvas_Varsamopoulos/publication/329362532/figure/fig5/AS:699592479870977@1543807253596/Structure-of-the-LSTM-cell-and-equations-that-describe-the-gates-of-an-LSTM-cell.jpg)

![](https://www.mdpi.com/water/water-11-01387/article_deploy/html/images/water-11-01387-g004.png)

![](https://www.researchgate.net/publication/301318916/figure/fig2/AS:362121620672514@1463347930162/Detailed-architecture-of-the-peephole-LSTM.png)

![](https://colah.github.io/posts/2015-08-Understanding-LSTMs/img/LSTM3-var-GRU.png)