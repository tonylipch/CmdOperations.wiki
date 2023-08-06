<!DOCTYPE html>
<html>

<head>
  <title>SimpleCalc - Command Line Calculator</title>
</head>

<body>
  <h1>SimpleCalc - Command Line Calculator</h1>
  <p>SimpleCalc is a command-line calculator application that performs basic arithmetic operations (addition,
    subtraction, multiplication, and division) on two integer operands. The calculator uses the <code>cmdlineproc</code>
    library for parsing command-line arguments and processing them into the application.</p>

  <h2>Usage</h2>
  <p>To use SimpleCalc, you can run the <code>simplecalc.jar</code> file with the following command:</p>
  <pre><code>java -jar simplecalc.jar &lt;options&gt;</code></pre>
  <p>Replace &lt;options&gt; with the desired command-line options to perform the calculations.</p>

  <h3>Available Options</h3>
  <ul>
    <li><code>-h</code>, <code>--help</code>: Displays the help message with information about available options and how
      to use them.</li>
    <li><code>-l</code>, <code>--left</code>: Specifies the left operand for the arithmetic operation.</li>
    <li><code>-r</code>, <code>--right</code>: Specifies the right operand for the arithmetic operation.</li>
    <li><code>-o</code>, <code>--operation</code>: Specifies the arithmetic operation to be performed. The available
      operations are <code>plus</code> (addition), <code>minus</code> (subtraction), <code>mul</code>
      (multiplication), and <code>div</code> (division).</li>
  </ul>

  <h3>Examples</h3>
  <ol>
    <li>Addition:</li>
    <pre><code>java -jar simplecalc.jar -l 10 -r 5 -o plus</code></pre>
    <p>Output: 10 + 5 = 15</p>
    <li>Subtraction:</li>
    <pre><code>java -jar simplecalc.jar -l 15 -r 8 -o minus</code></pre>
    <p>Output: 15 - 8 = 7</p>
    <li>Multiplication:</li>
    <pre><code>java -jar simplecalc.jar -l 6 -r 4 -o mul</code></pre>
    <p>Output: 6 * 4 = 24</p>
    <li>Division:</li>
    <pre><code>java -jar simplecalc.jar -l 20 -r 5 -o div</code></pre>
    <p>Output: 20 / 5 = 4</p>
  </ol>

  <h3>Error Handling</h3>
  <ul>
    <li>If you attempt to divide by zero (i.e., set the right operand to 0 with the <code>div</code> operation), the
      calculator will throw an <code>IllegalArgumentException</code> with the message "Division by zero is not
      allowed."</li>
    <li>If you use an invalid operation (i.e., an operation other than <code>plus</code>, <code>minus</code>,
      <code>mul</code>, or <code>div</code>), the calculator will throw an <code>IllegalArgumentException</code> with
      the message "Unknown operation: &lt;operation&gt;".</li>
  </ul>