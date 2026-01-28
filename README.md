class Employee:
    # Constructor
    def __init__(self, name, age, service_year, salary):
        self.__name = name
        self.__age = age
        self.__service_year = service_year
        self.__salary = salary

    # Accessor methods
    def get_name(self):
        return self.__name

    def get_age(self):
        return self.__age

    def get_service_year(self):
        return self.__service_year

    def get_salary(self):
        return self.__salary

    # Destructor
    def __del__(self):
        print("Employee object destroyed.")
