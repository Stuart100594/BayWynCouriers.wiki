# **BayWyn Couriers - Delivery and Client Management System**

## **Overview**

The BayWyn Couriers system is a **Windows Forms application** designed for managing courier delivery tasks and client information. The application includes authentication, client management, and delivery status updates.

## Key Features
**User Authentication:** Verifies user credentials via a login system.

**Delivery Management:** Allows tracking, updating, and canceling of deliveries.

**Client Management:** Enables adding new clients and managing their details.

**Responsive UI:** Interactive form elements with helpful tooltips for a better user experience.

**Error Handling:** Ensures graceful error recovery when issues arise with database connections or queries



## Project Structure


**LoginForm.cs:**  Handles user authentication and UI interactions

**DeliveryManager.cs:**  Handles delivery management operations such as tracking and cancellation

**Clients.cs:**  Handles client management operations such as adding new clients

**DashboardForm.cs:**  Main dashboard displayed after login success

**App.config:**  Contains database connection settings

**BayWynCouriers.csproj:**  Project configuration file

**bin:**  Compiled executable files

**obj:**  Intermediate build files

**Properties:**  Application properties and resources

***

# LoginForm - User Authentication
The LoginForm serves as the gateway to the BayWyn Couriers system, handling user authentication and role verification.

## Key Features

✅ Secure login authentication using SQL Server

✅ Role-based redirection to ensure proper access control

✅ Error handling for incorrect credentials

✅ Password encryption for security


## Login Form Code Overview



    public LoginForm()
    {
        InitializeComponent();
    }

    private void btnLogin_Click(object sender, EventArgs e)
    {
        string username = txtUsername.Text.Trim();
        string password = txtPassword.Text.Trim();

        if (string.IsNullOrEmpty(username) || string.IsNullOrEmpty(password))
        {
            MessageBox.Show("Please enter both username and password.", "Login Error", MessageBoxButtons.OK, MessageBoxIcon.Warning);
            return;
        }

        AuthenticateUser(username, password);
    }

    private void AuthenticateUser(string username, string password)
    {
        try
        {
            using (SqlConnection connection = new SqlConnection(connectionString))
            {
                string query = "SELECT CourierID, StaffName, Gender, StaffRole FROM Staff WHERE Username = @Username AND Password = @Password";
                SqlCommand command = new SqlCommand(query, connection);
                command.Parameters.AddWithValue("@Username", username);
                command.Parameters.AddWithValue("@Password", password);  // Consider hashing for security

                connection.Open();
                SqlDataReader reader = command.ExecuteReader();

                if (reader.Read())
                {
                    int courierID = Convert.ToInt32(reader["CourierID"]);
                    string staffName = reader["StaffName"].ToString();
                    string gender = reader["Gender"].ToString();
                    string staffRole = reader["StaffRole"].ToString();

                    // Redirect to Dashboard with user info
                    DashboardForm dashboard = new DashboardForm(courierID, staffName, gender, staffRole);
                    dashboard.Show();
                    this.Hide();
                }
                else
                {
                    MessageBox.Show("Invalid username or password.", "Authentication Failed", MessageBoxButtons.OK, MessageBoxIcon.Error);
                }
            }
        }
        catch (Exception ex)
        {
            MessageBox.Show("Error connecting to database: " + ex.Message, "Database Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
        }
    }


## Login Form (LoginForm.cs)

**Authentication:**

* User enters a username and password.

* The application verifies these credentials against the Staff table in the database.

* If authentication is successful, the user is redirected to the DashboardForm.


**Password Visibility Toggle:**

* Users can show or hide their passwords by clicking the corresponding icons.

**Window Controls:**

* Includes minimize and close functionality with tooltips for user guidance.


## Access Control & Security Measures
* Role-based login validation ensures users only access relevant pages.

* Secure authentication using a parameterized query to prevent SQL injection.

* Future enhancement: Implement password hashing for added security.

## Navigation & Role-Based Access Control
### Restricted Pages
| Role                   | Clients Page | Deliveries Page | Reports Page | Couriers Page |
|------------------------|-------------|----------------|--------------|--------------|
| **Courier**           | ❌ No        | ❌ No          | ❌ No        | ✅ Yes       |
| **Logistics Coordinator** | ✅ Yes       | ✅ Yes         | ✅ Yes       | ❌ No       |
| **Manager/Admin**      | ✅ Yes       | ✅ Yes         | ✅ Yes       | ❌ No       |

## Access Control Implementation
![image](https://github.com/user-attachments/assets/d652d982-1803-4d69-95a6-a2083feae283)



***

# How It Works
## Delivery Management (DeliveryManager.cs)
**Get Active Deliveries:**

* Displays all deliveries with status not equal to "Completed".

* Optionally, includes deliveries marked as "Cancelled" by passing a parameter.


**Cancel Delivery:**

* Cancels a specific delivery by updating its status in the database to "Cancelled".

## Client Management (Clients.cs)
**Add Client:**

* Allows new clients to be added to the database with details such as business name, address, phone number, email, and notes.

* Returns the newly created ClientID after a successful insertion.

***


# DashboardForm - User Control Panel
**Once logged in**, the DashboardForm serves as the central hub for managing deliveries, clients, couriers, and reports.

## Key Features
✅ Dynamic panel-based navigation

✅ Role-based access control

✅ Real-time clock display

✅ Client and delivery management

✅ Courier tracking

## Code Overview

    public DashboardForm(int courierID, string StaffName, string Gender, string StaffRole)
    {
        InitializeComponent();
        lblUsername.Text = StaffName;

        this.StaffRole = StaffRole.Trim().ToLower();  

        // Assign courier ID
        currentCourierID = courierID;
        MessageBox.Show($"Courier ID set: {currentCourierID}");  

        // Set profile avatar
        picBoy.Visible = Gender.Trim().ToLower() == "male";
        picGirl.Visible = Gender.Trim().ToLower() == "female";

        // Load data into UI components
        LoadUpClients();
        comBoxClientType.Items.Add("Contracted");
        comBoxClientType.Items.Add("Non-Contracted");
        comBoxTimeslots.DataSource = GetAvailableTimeSlots();
        LoadCouriers();
        comBoxClientTypeDelivery.Items.Add("Contracted");
        comBoxClientTypeDelivery.Items.Add("Non-Contracted");
        dgvEditDelivery.SelectionMode = DataGridViewSelectionMode.FullRowSelect;
        LoadCourierDeliveries(currentCourierID);
    }

# Dashboard Form Features
# Edit Delivery
**Functionality:** Allows an admin to edit an existing delivery's details (Delivery ID, Courier, Time Slot, and Delivery Date).

## Components:

**DataGridView (dgvEditDelivery)**: Displays existing delivery data.

**TextBoxes (txtBoxDeliveryID)**: Shows the delivery ID for the selected delivery.

**ComboBoxes (cbEditDelivTimeslots, cbEditDelivCouriers)**: Allow selecting a new time slot and courier.

**DateTimePicker (dtpEditDelivery)**: Allows selecting a new delivery date.

## Methods:

**dgvEditDelivery_SelectionChanged:** Updates the UI when a delivery is selected.

**btnUpdateDelivery_Click:** Validates input and updates the delivery in the database.

# Cancel Delivery
**Functionality:** Admin can cancel a selected delivery.

## Components:

**DataGridView (dgvCancelDelivery)**: Displays active deliveries that can be canceled.

## Methods:

**btnCancelSelectedDelivery_Click:** Prompts for confirmation and cancels the delivery by updating its status in the database.

# Courier-Specific Deliveries
**Functionality:** Displays list of deliveries assigned to a specific courier. Couriers can accept or mark their deliveries as complete.

## Components:

**DataGridView (dgvCourierDeliveries)**: Displays list of active deliveries for the courier.

**TextBoxes (txtBoxCourDeliveryID, txtBoxDeliveryAddress, txtBoxDeliveryTime)**: Displays information about the selected delivery.

**ComboBoxes (cbCouriersList)**: List of available couriers.

**Buttons (btnAcceptDelivery, btnCompleteDelivery)**: Allows couriers to accept/complete deliveries.

## Methods:

**LoadCourierDeliveries (int courierID)**: Loads deliveries assigned to a specific courier.

**btnAcceptDelivery_Click:** Allows couriers to accept a delivery and updates its status to "Accepted".

**btnCompleteDelivery_Click:** Allows couriers to mark a delivery as complete and updates its status to "Completed".

# All Deliveries for the Current Month
**Functionality:** Allows the user to view the deliveries scheduled for the current month.

## Components:

**DataGridView (dgvAllDelivForMonth)**: Displays all deliveries for the current month.

## Methods:

**btnAllDelivForCurrentMonth_Click:** Retrieves deliveries scheduled for the current month and displays them in the DataGridView.

# All Deliveries for a Specific Courier
**Functionality:** Allows viewing deliveries for a selected courier on a particular date.

## Components:

**ComboBox (cmbCouriersList)**: List of couriers to select from.

**DateTimePicker (dtpDeliveryTimeCourPage)**: Selects a specific date.

**DataGridView (dgvAllDelivForCour)**: Displays deliveries for a selected courier on the selected date.

## Methods:

**btnGetAllDelivForCour_Click:** Retrieves deliveries for a selected courier on a specific date and display the results in the DataGridView.


***
# SQL Queries

## Update Delivery

![image](https://github.com/user-attachments/assets/8bbcf5fd-f26d-4866-9b72-1f9191f170c3)

## Cancel Delivery

![image](https://github.com/user-attachments/assets/74618b59-238e-4b87-ab6f-e50a0ff1f3f5)

## Get Deliveries by Courier

![image](https://github.com/user-attachments/assets/c1d92bd8-87dd-48c5-b803-af74998871ce)

## Get All Deliveries for Current Month

![image](https://github.com/user-attachments/assets/eb0bf036-05b0-440a-bf33-d878096a5a8a)

