The objects are streamed as JSON format, and SuperObject was chosen for deal with json transformation. SuperObject it's lighter  and less intrusive than DBX framework. He too have a good support to serialization through TSuperObjectHelper class helper.

The framework SuperObject is not compatible with OSX and iOS, for such is used DBXJson framework, which has no compatibility issues. By default SuperObject still used, enabling DBXJson only on MacOS environment.
You can configure DBXJson  as default framework disabling compiler directive ``USE_SUPER_OBJECT`` in the file ``DelphiRest.inc``.

For serialization work fine, the object must be declared as follows, with public fields. How public fields are a bad smell(IMHO), the serialization process will be improved to read `properties` too, and give some configuration options.
     
    TPerson = class(TObject)
    public 
      (* Reflect the server side object field names, for Java must be case-sensitive *)
      id: Integer;
      name: String;
      email: String;

      (* Static constructor *)
      class function NewFrom(Id: Integer; Name, EMail: String): TPerson;
    end;

Old RTTI (Delphi 7 to 2009)
-----------

Now serialization is available for delphi 2009 and older, using old RTTI(Run-time Type Information). This serialization mode is much more restricted, due to own limitations of existing RTTI in previous versions of Delphi.

There are some prerequisites for the class definition:

  - Are only accepted **properties**
  - The properties must be defined in the **published** section
  - The class should enable compiler directives to include type information at run-time.This can be done inheriting of TPersistent class, or declaring the class manually between compiler directives ``{$M+}`` and ``{$M-}.``

See the example below:

 - Inheriting TPersistent

        TPerson = class(TPersistent)
        private
        //omitted fields
        published
          property id: Integer read FId write FId;
          property name: String read FName write FName;
          property email: String read FEmail write FEmail;
        end;

 - Using compiler directives(no need to use inheritance)

         
        {$M+} or {$TYPEINFO ON}
        TPerson = class 
        private
        //omitted fields
        published
          property id: Integer read FId write FId;
          property name: String read FName write FName;
          property email: String read FEmail write FEmail;
        end;
        {$M-} or {$TYPEINFO OFF}

