# Usage of Open5GS

Open5GS is an open-source project designed to provide a complete 5G core network solution. This document will guide you through the basic usage of Open5GS, including how to start the services, configure network elements, and access the dashboard.

## Starting the Open5GS Services

Once you have successfully installed Open5GS, you can start the core network services using the following commands. Make sure you have the necessary permissions.

```bash
# Start all Open5GS services
sudo systemctl start open5gs

Configuring Network Elements

Open5GS provides several components that need to be configured for proper network operation. The primary configuration files are located in the /etc/open5gs directory. Below are the most important components:

1. AMF (Access and Mobility Management Function)

Edit the AMF configuration file:

sudo nano /etc/open5gs/amf.yaml

Make necessary changes such as PLMN ID, and then save and exit.

2. SMF (Session Management Function)

Edit the SMF configuration file:

sudo nano /etc/open5gs/smf.yaml

Update parameters like UPF addresses and other session-related settings.

3. UPF (User Plane Function)

Edit the UPF configuration file:

sudo nano /etc/open5gs/upf.yaml

Adjust the configuration to match your network setup.

Accessing the Open5GS Dashboard

Open5GS comes with a web-based dashboard that provides an overview of the network status and statistics.

	1.	Start the MongoDB Service (if not already running):

sudo systemctl start mongodb


	2.	Access the Dashboard:
Open your web browser and navigate to:

http://<your-server-ip>:3000

Replace <your-server-ip> with the IP address of your server.

	3.	Log In:
Use the default credentials:
	•	Username: admin
	•	Password: open5gs
Make sure to change the default password after your first login.

Testing the Setup

To verify that your Open5GS installation is functioning correctly, you can use testing tools such as:

	•	Ping the AMF:

curl http://<your-server-ip>:80


	•	Check logs for any errors:

journalctl -u open5gs -f



Conclusion

This document serves as a brief introduction to using Open5GS. For advanced configurations and features, please refer to the respective component documentation. If you encounter any issues, consult the [Troubleshooting](https://github.com/JoftheV/open5gs/wiki/troubleshooting.md) guide or seek assistance from the community.

Additional Resources

	•	[Open5GS GitHub Repository](https://github.com/open5gs/open5gs)
	•	[Open5GS Documentation](https://open5gs.org/docs/)

### Steps to Finalize

1. **Create the File**: If you haven't done so already, create a new file named `usage.md` in your Open5GS wiki directory.

2. **Copy the Final Content**: Paste the finalized content above into the `usage.md` file.

3. **Commit Your Changes**: Use the following commands to add, commit, and push your changes to the repository:

   ```bash
   git add usage.md
   git commit -m "Finalize usage instructions for Open5GS"
   git push origin main

	4.	Review on GitHub: After pushing, visit your GitHub wiki page to confirm that the usage.md file is displayed correctly and that all links and instructions are functional.
	5.	Test the Links: Ensure that the links to the GitHub repository and the Open5GS documentation work as intended.