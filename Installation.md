### Flapjack's python package installation

#### Install requirements: 
* Git
* Environment manager of your preference
* python >= 3.8

#### Installation
<pre>
<code>
$ conda create -n flapjack python=3
$ conda activate flapjack
$ git clone https://github.com/RudgeLab/pyFlapjack.git
$ cd flapjack/
$ pip install -e .
$ conda install -c plotly plotly-orca 
</code>
</pre>

Start using this package following the [notebooks](https://github.com/RudgeLab/pyFlapjack/tree/master/notebooks) in this repository.