* Each Turbidibuoy sends data via LoRa to our on-site gateway, this connects with 4G and forwards MQTT data packets to our Melbourne Uni server, a virtual machine at Melbourne Uni. 

* Node-red is used to recieve, format and filter the data then inserts into our Postgres database. Node-red is also used for sending us leak alerts via text messaging using a Twilio account, and directly recieves user-input, wetland outlet, level gauge readings via our dashboard.

* Our R Shiny app queries the postgres data and displays it for easy data interpretation. By default, the live data is displayed as calibrated turbidity (NTU). There is an option to interrogate individual turbidibuoy data by clicking a checkbox and this displays many variables such as battery voltage, open water temperature and raw values. It can be found here: http://iot_vm.unimelb-mdap-russell.cloud.edu.au:3838/MobileTurbidity/



<img height="300" alt="dash" src="https://github.com/user-attachments/assets/bda4baa9-53d9-4965-838b-0d7f69e5c621" />
