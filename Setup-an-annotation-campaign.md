## Import the dataset

_Need the staff access_

In the menu on the left side, open the “Datasets” link:

![Dataset link](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/adb7e678-82dc-4e75-a569-0477c8ebe3ce)

In the bottom of Dataset’s page, click on the “Import” button. 

In the modal you can see the list of datasets available for import. You can search for the desired one, select in and click “save changes” to confirm your import.

![Import dataset modal](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/d567b93e-255b-4d9c-b926-63608f47a88c)

The dataset should then appear in the list. 



## Create an annotation set _(optional)_
_The annotation set can be used for many campaigns. If a set already exists with the tags you want, you can skip this step._

Access APLOSE’s administration part: /backend/admin 

Look for “Annotation sets” in the “API” block and click on “Add” 

![Annotation set link](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/fd903de2-178d-4853-b279-4acbf5faae38)

You can fill in the form with the name of your set, the owner (you), and select the tags you need for your annotation campaigns. If you do not find the desired tags, you can click on the “+” button close to the tags list to create a new tag. 

![Annotation set form](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/2759ba72-447a-4ecb-a0f6-70532b23a7e2)

When your form is filled you can save it. 



## Create a confidence indicator set _(optional)_
_The confidence indicator set is optional for a campaign creation. Also, the confidence indicator set can be used for many campaigns. If you don’t need a confidence indicator set or a set already exists with the confidence indicators you want, you can skip this step._

Still in APLOSE’s administration part, look for “Confidence indicator sets” in the “API” block and click on “Add” 

![Confidence indicator set link](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/844ddcfb-7979-4c0e-b901-a2382805c01b)

You can fill in the form with the name of your set and save it. 

![Confidence indicator set form](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/81d7e8dc-61f6-4e40-9cce-a55e0bbfbbe9)

You can then look for the “Confidence indicators” in the “API” block and “Add” as many indicators as you need. 

![Confidence indicators link](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/fdb2ed8a-3959-452e-81f5-9fedd2c14da3)

For each indicator you must fill the label, the level and the associated set that you have just created. You can define an indicator as the default one for your set by checking the “is default” checkbox. 

![Confidence indicator form](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/160ae1ca-0503-4629-8496-d298157fc7c5)



## Create an annotation campaign

In the menu on the left side, open the “Annotation campaigns” link: 

![Annotation campaign link](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/7c126b35-0b24-4318-b40d-1ec41b402eeb)

In the bottom of Dataset’s page, click on the “New annotation campaign” button. 

You can fill in the form with your campaign name, select the annotation set and, optionally, the confidence indicator set. Set the “Annotation mode” as “whole file” and add the annotators for your campaign. You can then define the number of annotators you want to annotate each file and set the “wanted distribution method for files amongst annotators” as “sequential”. 

![Create annotation campaign form](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/7953515c-5322-4e2e-b026-9fab9b48cd35)

After submitting your new campaign, it should appear in the “Annotation campaigns” list. 

