###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Frontend Routes and Components

* `/`
  * `DoctorSearchForm`
* `/search`
  * `DoctorSearchForm`
  * `DoctorIndex`
    * `DoctorIndexItem`
* `/signup`
  * `SignUpForm`
* `/patient`
  * `DoctorSearchForm`
  * `PatientShow`
    * `PatientProfile`
    * `InsuranceShow`
    * `AppointmentIndex`
      * `AppointmentIndexItem`
* `/doctor/:doctorId`
  * `DoctorShow`
    * `DoctorProfile`
    * `SpecialtyIndex`
      * `SpecialtyIndexItem`
    * `InsuranceIndex`
      * `InsuranceIndexItem`
    * `AppointmentIndex`
      * `AppointmentIndexItem`
    * `ReviewIndex`
      * `ReviewIndexItem`
* `/booking/new`
  * `BookingForm`
* `/booking/:appointmentId/edit`
  * `BookingForm`
* `/review/:reviewId`
  * `ReviewForm`
* `/review/:reviewId/edit`
  * `ReviewForm`