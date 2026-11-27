# C++ Coding Rules

1. **Variable naming (`camelCase`):** Use descriptive `camelCase` names for variables and functions instead of single letters or unclear abbreviations.
   ```cpp
   double classAverage = 87.5;
   if (score >= 90) {
    grade = 'A';
}
// Reject out-of-range scores before updating class totals
if (score < 0 || score > 100) {
    return false;
}
std::cout << "Enter student name (or type 'end' to finish): ";
int studentCount = 0;
double totalAverage = 0.0;
