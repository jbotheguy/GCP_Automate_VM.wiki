Next thing we need to define its a clock that trigger a function a daily.

Note that the time format is defined with Cron expression.
As you can see in the images below this will run in a daily basis at 8:00 am

![image](https://user-images.githubusercontent.com/111457533/195604741-4a3fac82-4986-447e-9c5a-b509943fe373.png)

Next step in the configuration is to define the target type, in this case we would like to excecute the function defined before.
In the function defined before we need to copy from the Trigger tab **Trigger URL** and paste it in URL field.

**HTTP headers**: 
It is important to explicit **Content-Type** as **application/json** due to it is not the default option within GCP.

**HTTP body**:
At this point we will define which Virtual Machine we want to turn on, so we must specify the Json with the following parameters that will be sent in the POST. (project_id, zone, instance_name)
{"project_id":"xxx-dev-xxxx-analytics-xxxx", "zone":"us-central1-a", "instance_name":"myfirstvm"}

**Service Account**:
Remember to use the service account defined in the first step that has _Cloud function service agent_ role.


![image](https://user-images.githubusercontent.com/111457533/195612456-a7d85228-90b2-4e1e-a146-717c064a3c32.png)
