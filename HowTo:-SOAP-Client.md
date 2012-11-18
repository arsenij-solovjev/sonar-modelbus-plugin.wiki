TODO: How to test them?

To generate a client from a WSDL, 
1. copy the wsdl into resources/wsdl.
2. find the build declaration for the cxf plugin in the pom.xml. It should look like this
`
 <plugins>
    <plugin>
        <groupId>org.apache.cxf</groupId>
        <artifactId>cxf-codegen-plugin</artifactId>
        <version>${cxf.version}</version>
        <executions>
          <execution>
            <goals>
              <goal>wsdl2java</goal>
            </goals>
            <configuration>
              <sourceRoot>${basedir}/target/generated-sources</sourceRoot>
              <wsdlOptions>
                <wsdlOption>
                  <wsdl>
                    ${project.basedir}/src/main/resources/wsdl/modelbusrepository.wsdl
                  </wsdl>
                  <extraargs>
                    <extraarg>-client</extraarg>
                    <extraarg>-mark-generated</extraarg>
                  </extraargs>
                </wsdlOption>
              </wsdlOptions>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
` 
3. Edit the wsdl element to hold the location of your wsdl.
4. Run mvn clean install. This will generate the wsdl message types as well as the endpoints
5. Find the generated classes in target/generated-sources.
6. Move the new packages from generated-sources into the src package (eg. org.sonar.plugins.modelbus.wsclient.repository)
7. Write the client class (should look something like org.sonar.plugins.modelbus.wsclient.ModelBusRepositoryClient)
8. Be happy