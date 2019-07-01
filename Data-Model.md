Authentication service:

    {
       Role:Patient/Doctor
       Email: amit123@gmail.com
       Password:******
    }

    
Patient Service:

                {
              Name: Preeti
              Date_Of_Birth:1997-06-28
              Gender:Female
              Phone:9876543210
              Email: preeti123@gmail.com
              Appointments:[
                            {
                              Doctor Name:
                              Date:
                              Time:
                              Clinic Name:
                              Address:
                             }
                          ]
               }

Doctor Service:

                {
                Name:Kabir Singh
                Gender:Male
                Phone:9876543210
                Medical License:MN123
                Profile Image:
                Specialisation:Cardiologist
                Email:kabir123@gmail.com
                Password:******
                Clinic Name:NIMS
                Address:
                       {
                         State:Karnataka
                         City:Bangalore
                         Address Line:5th Block
                         Area:Koramangala
                         Pincode:560095
                       
                 }
               Appointments:[
                            {
                             Patient Name:
                             Phone:
                             Date:
                             Time:
                            }
                            ]
             }



Book Appointment Service:

                {
     Date:2019-07-01
     Time:02:30 PM
     
     Patient:
         {
      Name:Preeti
      Age:26
      Gender:Female
      Email:preeti123@gmail.com
      Phone:9876543210
     }

     Doctor:
           {
        Name:Kabir Singh
        Phone:9876543210
        Specialization:Cardiologist
        Clinic Name:NIMS
        Address:
              {
           State:Karnataka
           City:Bangalore
           Address Line:5th Block
           Area:Koramangala
           Pincode:560095
        }
      }
    }


Search Service:

       {
      Doctors:[
             {
               Name:
               Specialization:
               Clinic name:
               Address:
               Image:
              },
            ]
     
   }
Recommendation Service:

           {
         City:Bangalore
    }











