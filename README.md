# Check-Armstrong-Number
Write a function to check if a number is an Armstrong number.     Input: 153  Output: true 

    bool isArmstrong(int num) {
   int original = num;

    // count the digits
    int digits = 0;
    int temp = num;
    while (temp > 0) {
        digits++;
        temp /= 10;
    }

    // add up each digit raised to the power of the digit count
    int sum = 0;
    temp = num;
    while (temp > 0) {
        int d = temp % 10;
        int power = 1;
        for (int i = 0; i < digits; i++) {
            power *= d;
        }
        sum += power;
        temp /= 10;
    }

    return sum == original;
}

