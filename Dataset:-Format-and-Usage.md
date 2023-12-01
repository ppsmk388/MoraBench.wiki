### Weak Supervision:

We generated model outputs within a weak supervision setting using the [WRENCH](https://github.com/JieyuZ2/wrench) framework. We generate model outputs across 48 distinct weak supervision configurations on five datasets: SMS, AGNews, Yelp, IMDB, Trec.
The number of model outputs and the size of val/test set can are shown below:



<style type="text/css">
.tg  {border-collapse:collapse;border-color:#aaa;border-spacing:0;}
.tg td{background-color:#fff;border-color:#aaa;border-style:solid;border-width:1px;color:#333;
  font-family:Arial, sans-serif;font-size:14px;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{background-color:#f38630;border-color:#aaa;border-style:solid;border-width:1px;color:#fff;
  font-family:Arial, sans-serif;font-size:14px;font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-c3ow{border-color:inherit;text-align:center;vertical-align:top}
.tg .tg-7btt{border-color:inherit;font-weight:bold;text-align:center;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-7btt"></th>
    <th class="tg-7btt">IMDB <br>(20)</th>
    <th class="tg-7btt">IMDB <br>(100)</th>
    <th class="tg-7btt">AG News <br>(40)</th>
    <th class="tg-7btt">AG News <br>(200)</th>
    <th class="tg-7btt">Amazon Review <br>(250)</th>
    <th class="tg-7btt">Amazon Review <br>(1000)</th>
    <th class="tg-7btt">Yahoo! Answer <br>(500)</th>
    <th class="tg-7btt">Yahoo! Answer <br>(2000)</th>
    <th class="tg-7btt">Yelp Review <br>(250)</th>
    <th class="tg-7btt">Yelp Review <br>(1000)</th>
  </tr>
</thead>
<tbody>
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

### Prompt Selection:

We employed large language models and various prompts to generate diverse outputs, assessed using the [T0](http://github.com/bigscience-workshop/T0) benchmark.
The number of model outputs and the size of val/test set can are shown below:



