### Weak Supervision:

We generated model outputs within a weak supervision setting using the [WRENCH](https://github.com/JieyuZ2/wrench) framework. We generate model outputs across 48 distinct weak supervision configurations on five datasets: SMS, AGNews, Yelp, IMDB, Trec.
The number of model outputs and the size of val/test set can are shown below:


<table class="tg">
<thead>
  <tr>
    <th class="tg-7btt"></th>
    <th class="tg-7btt" colspan="10">Dataset  </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-7btt" rowspan="2"></td>
    <td class="tg-7btt" colspan="2">IMDB </td>
    <td class="tg-7btt" colspan="2">AG News </td>
    <td class="tg-7btt" colspan="2">Amazon Review </td>
    <td class="tg-7btt" colspan="2">Yahoo! Answer</td>
    <td class="tg-7btt" colspan="2">Yelp Review</td>
  </tr>
  <tr>
    <td class="tg-c3ow">20</td>
    <td class="tg-c3ow">100</td>
    <td class="tg-c3ow">40</td>
    <td class="tg-c3ow">200</td>
    <td class="tg-c3ow">250</td>
    <td class="tg-c3ow">1000</td>
    <td class="tg-c3ow">500</td>
    <td class="tg-c3ow">2000</td>
    <td class="tg-c3ow">250</td>
    <td class="tg-c3ow">1000</td>
  </tr>
  <tr>
    <td class="tg-7btt">Output<br>Number</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
  </tr>
  <tr>
    <td class="tg-7btt">Val/Test<br>Size</td>
    <td class="tg-c3ow">2000</td>
    <td class="tg-c3ow">2000</td>
    <td class="tg-c3ow">10000</td>
    <td class="tg-c3ow">10000</td>
    <td class="tg-c3ow">25000</td>
    <td class="tg-c3ow">25000</td>
    <td class="tg-c3ow">50000</td>
    <td class="tg-c3ow">50000</td>
    <td class="tg-c3ow">25000</td>
    <td class="tg-c3ow">25000</td>
  </tr>
</tbody>
</table>


### Semi-supervised Learning:

Leveraging the [USB](http://github.com/microsoft/Semi-supervised-learning) benchmark, model outputs were obtained from 12 semi-supervised methods across five datasets: IMDB, Amazon Review, Yelp Review, AGNews and Yahoo! Answer. 
The number of model outputs and the size of val/test set can are shown below:


<table class="tg">
<thead>
  <tr>
    <th class="tg-7btt"></th>
    <th class="tg-7btt" colspan="10">Dataset  </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-7btt" rowspan="2"></td>
    <td class="tg-7btt" colspan="2">IMDB </td>
    <td class="tg-7btt" colspan="2">AG News </td>
    <td class="tg-7btt" colspan="2">Amazon Review </td>
    <td class="tg-7btt" colspan="2">Yahoo! Answer</td>
    <td class="tg-7btt" colspan="2">Yelp Review</td>
  </tr>
  <tr>
    <td class="tg-c3ow">20</td>
    <td class="tg-c3ow">100</td>
    <td class="tg-c3ow">40</td>
    <td class="tg-c3ow">200</td>
    <td class="tg-c3ow">250</td>
    <td class="tg-c3ow">1000</td>
    <td class="tg-c3ow">500</td>
    <td class="tg-c3ow">2000</td>
    <td class="tg-c3ow">250</td>
    <td class="tg-c3ow">1000</td>
  </tr>
  <tr>
    <td class="tg-7btt">Output<br>Number</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
    <td class="tg-c3ow">400</td>
  </tr>
  <tr>
    <td class="tg-7btt">Val/Test<br>Size</td>
    <td class="tg-c3ow">2000</td>
    <td class="tg-c3ow">2000</td>
    <td class="tg-c3ow">10000</td>
    <td class="tg-c3ow">10000</td>
    <td class="tg-c3ow">25000</td>
    <td class="tg-c3ow">25000</td>
    <td class="tg-c3ow">50000</td>
    <td class="tg-c3ow">50000</td>
    <td class="tg-c3ow">25000</td>
    <td class="tg-c3ow">25000</td>
  </tr>
</tbody>
</table>




### Prompt Selection:

We employed large language models and various prompts to generate diverse outputs, assessed using the [T0](http://github.com/bigscience-workshop/T0) benchmark.
The number of model outputs and the size of val/test set can are shown below:

<table class="tg">
<thead>
  <tr>
    <th class="tg-7btt"></th>
    <th class="tg-7btt" colspan="8">Dataset  </th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-7btt"></td>
    <td class="tg-7btt">WSC<br></td>
    <td class="tg-7btt">Story<br> </td>
    <td class="tg-7btt">CB<br></td>
    <td class="tg-7btt">RTE<br></td>
    <td class="tg-7btt">WiC</td>
    <td class="tg-7btt">ANLI1</td>
    <td class="tg-7btt">ANLI1</td>
    <td class="tg-7btt">ANLI1</td>
  </tr>
  <tr>
    <td class="tg-7btt"> Prompt<br>Number</td>
    <td class="tg-c3ow">10</td>
    <td class="tg-c3ow">6</td>
    <td class="tg-c3ow">15</td>
    <td class="tg-c3ow">10</td>
    <td class="tg-c3ow">10</td>
    <td class="tg-c3ow">15</td>
    <td class="tg-c3ow">15</td>
    <td class="tg-c3ow">15</td>
  </tr>
  <tr>
    <td class="tg-7btt">Val/Test<br>Size<br></td>
    <td class="tg-c3ow">104</td>
    <td class="tg-c3ow">3742</td>
    <td class="tg-c3ow">56</td>
    <td class="tg-c3ow">277</td>
    <td class="tg-c3ow">638</td>
    <td class="tg-c3ow">1000</td>
    <td class="tg-c3ow">1000</td>
    <td class="tg-c3ow">1200</td>
  </tr>
</tbody>
</table>

