
def find_second_largest(numbers):
    unique_numbers = sorted(set(numbers), reverse=True)

    if len(unique_numbers) < 2:
        return None

    return unique_numbers[1]


if __name__ == "__main__":
    values = [12, 45, 7, 45, 30, 18]

    print(f"Numbers: {values}")
    print(f"Second largest: {find_second_largest(values)}")
