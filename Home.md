**Capstone Project Proposal**

For this project, in discussion with my mentor, a classification-based objective was decided upon. Three datasets suitable for such a task and their respective objectives are described below, followed by a table providing an overview of these datasets.

**Topic 1 - Credit Approval:**   
This dataset is comprised of credit card application data. The object is to predict whether an applicant is successful or not.  

**Topic 2 - Census Data:**  
The objective is to predict whether income exceeds $50,000 per annum based on census data.  

**Topic 3 – Bank Marketing:**   
This dataset is comprised of data collected during a marketing campaign by a Portuguese Bank. The objective is to predict if the client will subscribe to a term deposit.  


<table class="w3-table-all" style="width:100%">
<tr>
	<th>Name</th>
	<th>Default Task</th>
	<th>Missing Data</th>		
	<th># Instances</th>
        <th># Attributes</th>
</tr>
<tr>
	<td>Credit Approval</td>
	<td>Classification</td>
	<td>Yes</td>		
	<td>690</td>
        <td>15</td>
</tr>
<tr>
	<td>Census Income</td>
	<td>Classification</td>
	<td>Yes</td>		
	<td>48,842</td>
        <td>14</td>
</tr>
<tr>
	<td>Bank Marketing</td>
	<td>Classification</td>
	<td>No</td>		
	<td>45,211</td>
        <td>17</td>
</tr>
</table>


**Table 1:	Dataset Characteristics**

Note: All datasets were sourced from the UCI repository: https://archive.ics.uci.edu/ml/datasets.html.  

Once the data-wrangling is complete, the first step in the model-specific aspect of this project shall be to split the data into two cohorts, the data from which we shall use to build our classification model (Training Data) and the remaining data which shall be used to test the discriminatory ability of our model (Test Data). These will be apportioned 70% and 30% respectively.


