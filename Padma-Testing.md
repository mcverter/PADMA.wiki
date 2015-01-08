 Before you implement PADMA, please make absolutely sure that it passes all of these tests of functionality.
 Report any issues to mitchell.verter@gmail.com

The following tasks should be verified by end users before adopting the code base.

(1) about.php
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and learn information about the project 

(2) advanced_search.php
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page, where they can thoroughly search the database

(3) change_password_page.php	
*  (Y/N) Users, Researchers, and Administrators can visit the page and change their passwords
*  (Y/N) Guests can not reach this page

(4) contact.php	
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and contact PADMA staff

(5) delete_experiment.php	
*  (Y/N)  Administrator or Researcher can visit the page and delete experiments.
*  (Y/N)  Guests and Users can not reach this page

(6)  delete_reference.php	 
*  (Y/N) Administrator can visit the page and delete version reference.
*  (Y/N) Guests, Users, and Researchers can not reach this page

(7) documentation.php	
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and links to documents in documentation/ folder

(8) edit_experiment.php  
*  (Y/N) Administrator or Researcher can visit the page and edit experiment description
*  (Y/N)  Guests and Users can not reach this page

(9) edit_profile.php	
*  (Y/N) Users, Researchers, and Administrators can visit the page and edit profile information.
*  (Y/N)  Guests can not reach this page

(10) experiment_list.php 
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and can view a list of experiment.

(11) faq.php	
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and can view the Frequently Asked Questions

(12) index.php 
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and can view the Main page

(13) manage_data_main.php 
*  (Y/N) Researchers and Administrators can visit the page and manage experiments and reference versions.	
*  (Y/N)  Guests and Users can not reach this page

(14) manage_users.php	 
*  (Y/N) Administrators can visit the page and  manage PADMA users.
*  (Y/N)  Guests, Users, and Researchers can not reach this page
  
(15) new_user_terms.php	
*  (Y/N)  Guests can visit the page and agree to be a New User
*  (Y/N)  Users, Researchers, and Administrators can not reach this page

(16) registration.php	
*  (Y/N)  Guests can visit the page and agree to be a New User
*  (Y/N)  Guests must agree to the New User Terms of agreement to reach this page
*  (Y/N)  Guests who do not agree to these terms can not reach this page.
*  (Y/N)  Users, Researchers, and Administrators can not reach this page

(17) search_main.php	
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and can view the menu of search choices 

(18) search_result.php	
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and can view the result of search 

(20) support.php	
*  (Y/N) Guests, Users, Researchers, and Administrators can visit the page and can view support information for PADMA

(21) upload_agreement.php 
*  (Y/N) Administrator or Researcher can visit the page and agreement to the rules for uploading experiment
*  (Y/N) Guests and Users can not reach this page

(22) upload_experiment.php	: Administrator or Researcher upload experiment
*  (Y/N) Administrator or Researcher can visit the page and upload experiments
*  (Y/N) Researchers and Administrators must agree to the upload agreement to reach this page
*  (Y/N) Researchers and Administrators who do not agree to these terms can not reach this page.
*  (Y/N) Guests and Users can not reach this page

(23) upload_reference.php	: Administrator upload version reference
*  (Y/N) Administrator or Researcher can visit the page and upload reference version
*  (Y/N) Guests, Users, and Researchers can not reach this page
