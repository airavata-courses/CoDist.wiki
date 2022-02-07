The Installation procedure and the API details is written in the README of `dev-plotting` branch.

This will include the code references and the libraries we used in this service and the reason behind their choosing.

* To access and download the AWS S3 data based on the required parameter we used  [Nexradraws](https://nexradaws.readthedocs.io/en/latest/Tutorial.html#Tutorial) library.
* [Unidata Python Galary](https://unidata.github.io/python-gallery/examples/Nexrad_S3_Demo.html#subset-data) This was used because of the specific reason as to how should we go about actually getting the data we want from the file, different types of elevation and products. The given demo code was perfect for our task and we were able to plot the data.
* [FLASK](https://flask.palletsprojects.com/en/2.0.x/) This was actually our second choice. The [FAST API](https://fastapi.tiangolo.com/) was first choice because of ease of implementation but we discovered a error in requests library used by uvicorn distribution for running the Fast API module. We tried searching and found it is an error in requests library, looking for how would we solve it was taking immense time that we did not have. So we decided to switch to Flask.
 