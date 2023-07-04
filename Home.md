# TryMe Wiki
Welcome to the TryMe Wiki! This comprehensive resource is dedicated to provide detailed insights into TryMe and its extensive array of features, accompanied by illustrative screenshots. To enhance convenience, we have included a designated folder named "example" within the repository, housing a sample machine learning (ML) model and a set of training and testing CSV data. These files will serve as a reference throughout this wiki, illustrating the practical usage of TryMe. For a concise overview of the tool, we recommend referring to the README file located in the repository.

## Background
TryMe was specifically developed to provide business teams and product managers with a straightforward and user-friendly solution for evaluating the effectiveness of machine learning models. It caters to tabular data formats, enabling users to effortlessly modify input values as needed and utilize them for making predictions. The current version of TryMe offers support for XGBoost models, while future updates will introduce compatibility with additional machine learning models.

## Prerequisites
* A trained machine learning model
* An input data to be used as example (`train.csv` or `test.csv`)

The CSV files inside the "example" folder come from a [Kaggle Playground competition](https://www.kaggle.com/competitions/playground-series-s3e14) whereas the provided XGBoost model is a pre-trained model with some tuning.

## Usage
1. Open TryMe on your browser by opening `http://localhost:5173/model`
2. Upload the XGBoost model by pressing `Select Model File` button 
<img width="1462" alt="Screenshot 2023-07-04 at 23 11 00" src="https://github.com/jegun19/try-me/assets/44629525/54698bbb-960e-46f0-9b65-a46d056e9289">

3. After selecting the file, press `Upload` button. Upon success, a popup will be shown to the user.
<img width="900" alt="Screenshot 2023-07-04 at 23 12 46" src="https://github.com/jegun19/try-me/assets/44629525/d97737df-1082-4b7f-95f5-366183d8c25b">

4. Next, upload the example input file by pressing `Choose File` button under the `Upload CSV file` header. The preview of the first 5 rows of the file will then be shown to user. 
<img width="1276" alt="Screenshot 2023-07-04 at 23 19 55" src="https://github.com/jegun19/try-me/assets/44629525/1d247e3c-e641-4e5d-b9ba-7f7fba7ccc77">

5. Input fields corresponding to the columns on the file will then be shown. Users can choose to copy the values of any of the data rows to the input fields by pressing `Copy Value` button on the right side of each row. All input fields need to be filled before performing prediction. 
<img width="1238" alt="Screenshot 2023-07-04 at 23 20 17" src="https://github.com/jegun19/try-me/assets/44629525/67ef625f-4dd8-4dab-b198-cf4485119b06">

6. If users choose training data, which contain the output label, it needs to be removed before performing prediction. This can be done by ticking the selector at the bottom of the page and selecting the output column name in the selector. In the example, `train.csv` file contains a column called `yield`, which is the prediction target. 
<img width="1286" alt="Screenshot 2023-07-04 at 23 20 38" src="https://github.com/jegun19/try-me/assets/44629525/c78204d8-eb30-453f-8d88-58ca0702b1b6">

7. After users press on `Get Prediction` button, a popup dialog will be shown to confirm their selection, alongside with the column they chose to remove, if any.
<img width="492" alt="Screenshot 2023-07-04 at 23 20 50" src="https://github.com/jegun19/try-me/assets/44629525/934c353f-5606-45fa-ac59-8affea3fba9a">

8. Finally, after pressing OK, the prediction result will be shown
<img width="1240" alt="Screenshot 2023-07-04 at 23 21 07" src="https://github.com/jegun19/try-me/assets/44629525/3a17102c-e6f8-463f-8c22-51b2b1a0d374">