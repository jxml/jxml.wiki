Example.jxml

    <Element xmlns="jx/ui">
      <script><![CDATA[
        Example.init = function() {
          // Initialization for class. Runs once
          Example.REGEX = /testing/g; // Sets class variable. There is no access to instance variables
        }
    
        var component_state = false; // Instance variable
    
        function test(string) { // Instance method
          component_state = REGEX.test(string); // Automatic access to class variables
        }
      ]]></script>
    </Element>