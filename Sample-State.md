###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "email@email.com",
        first_name: "John",
        last_name: "Doe",
        date_of_birth: "2000-01-01",
        insurance_id: 1,
        appointments: [1, 3],
        reviews: [1] 
      }
    },
    providers: {
      1: {
        id: 1,
        npi: 1234567890,
        first_name: "Jane",
        last_name: "Doe",
        degree: "MD",
        education: "David Geffen School of Medicine at UCLA",
        address: "757 Westwood Plaza, Los Angeles, CA 90095",
        appointments: [1, 2],
        specialties: [1, 2],
        insurances: [1, 2]
      },
      2: {
        id: 2,
        npi: 0987654321,
        first_name: "John",
        last_name: "Dorian",
        degree: "DO",
        education: "Kaiser Permanente Bernard J Tyson School of Medicine",
        address: "4760 Sunset Blvd, Los Angeles, CA 90027",
        appointments: [3],
        specialties: [1],
        insurances: [1, 2]
      },
    },
    appointments: {
      1: {
        id: 1,
        appointment_time: "2021-11-01T17:00:00.000Z",
        provider_id: 1
      },
      2: {
        id: 2,
        appointment_time: "2021-11-01T17:30:00.000Z",
        provider_id: 1
      },
      3: {
        id: 3,
        appointment_time: "2021-11-15T17:00:00.000Z",
        providerId: 2
      }
    },
    reviews: {
      1: {
        id: 1,
        appointment_id: 1,
        overall_rating: 5,
        bedside_manner_rating: 5,
        wait_time_rating: 5,
        body: "Excellent bedside manner. Did not wait."
      },
      2: {
        id: 2,
        appointment_id: 2,
        overall_rating: 4,
        bedside_manner_rating: 5,
        wait_time_rating: 3,
        body: "Excellent bedside manner. Average wait time."
      }
    },
    specialties: {
      1: {
        id: 1,
        specialty_name: "Internal Medicine"
      },
      2: {
        id: 2,
        specialty_name: "Family Practice"
      }
    },
    insurances: {
      1: {
        id: 1,
        hios_id: 80046,
        carrier: "Blue Shield of California",
        plan_id: "70285CA8060001",
        plan: "Silver 70 Trio HMO"
      },
      2: {
        id: 2,
        hios_id: 80046,
        carrier: "Blue Shield of California",
        plan_id: "70285CA1270001",
        plan: "Gold 80 PPO"
      }
    }
  },
  session: {
    currentUserId: 1
  },
  ui: {
    modal: true/false,
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    signUpForm: ["Please type a name.", "Oops! Try a valid date.", "Please enter a valid email"]
  } 
}

```