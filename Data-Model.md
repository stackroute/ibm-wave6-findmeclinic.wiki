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
                              Doctor Name:Kabir Singh
                              Date:2019-07-02
                              Clinic Name:Regency Clinic
                              Address:89/43 D Block,Preet Vihar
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
                Qualification:MBBS,FRCS
                Specialisation:Cardiologist
                Practise_started_date:2000-06-28
                Email:kabir123@gmail.com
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
                             Date:2019-07-02
                             Time:6:00-9:00
                             [
                             {
                             Patient Name:Preeti
                             Date_Of_Birth:1997-06-28
                             Gender:Female
                             Phone:9876543210
                             }
                            ]
                           }
                          ]
             }



Book Appointment Service:

                {
      Booking Id:001
      Date:2019-07-02
      
      
       Patient:[
       {
      Name:Preeti
      Date_Of_Birth:1997-06-28
      Gender:Female
      Email:preeti123@gmail.com
      Phone:9876543210
      Doctor:
           {
        Name: Kabir Singh
        Email: kabir123@gmail.com
        }
       }
       ]
      }
    
Recommendation Service:

           {
      
    }











