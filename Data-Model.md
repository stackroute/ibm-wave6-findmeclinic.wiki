Authentication service:

    User:
       {
      Email:String
      Password:String
    }

    Doctor:
         {
        Email:String
        Password:String
    }

    Clinic:
          {
        Email:String
        Password:String
    }

User Service:

    User Profile:
                {
              Name:String
              Phone:Int
              Email:String
              Password:String
    }

Doctor Service:

     Doctor Profile:
                   {
                Name:String
                Phone:Int
                Gender:String
                Specialization:String
                Medical License:String
                Password:String
                Profile Image:byte[]
                Address:
                       {
                         Clinic Name:String
                         City:String
                         State:String
                         Pincode:Int
                         Phone:Int
                         Email:String
                         Image:byte[]
                 }
      }

Resource Service:

     Clinic:
           {
        Clinic Name:String
        Email:String
        Phone:Int
        Password:String
        Image:byte[]
        Address:
               {
                 City:String
                 State:String
                 Pincode:Int
        }
     }

     Lab:
        {
     }

     Pharmacy:
             {
     }

Appointment Service:

     User:
         {
      Name:String
      Email:String
      Phone:Int
      Time Slot:Time
     }

     Doctor:
           {
        Name:String
        Email:String
        Phone:Int
        Time Slot:Time
        User:
             {
              Name:String
              Phone:Int
              Time Slot:Time
        }
     }



Search Service:

Recommendation Service:











