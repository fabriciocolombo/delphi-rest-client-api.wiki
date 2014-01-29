Delpi REST Client uses the [JSON](http://www.json.org/) format over HTTP. The [SuperObject](https://code.google.com/p/superobject/) library handles transformation to and from Delphi types. SuperObject is lighter and less intrusive than the standard [DBXJson](http://docwiki.embarcadero.com/Libraries/XE5/en/Data.DBXJSON) library. SuperObject also adds the ``TSuperObjectHelper`` class helper to ``TObject`` which adds two ``FromJson`` constructors and a ``ToJson`` method to any ``TObject`` descendant:

    TSuperObjectHelper = class helper for TObject
    public
      function ToJson(ctx: TSuperRttiContext = nil): ISuperObject;
      constructor FromJson(const obj: ISuperObject; ctx: TSuperRttiContext = nil); overload;
      constructor FromJson(const str: string; ctx: TSuperRttiContext = nil); overload;
    end;

SuperObject is incompatible with MacOS X and iOS, so DBXJson is available as a fallback for compatibility. SuperObject is the default on supported platforms. Disabling the ``USE_SUPER_OBJECT`` compiler directive in ``DelphiRest.inc`` will force the use of DBXJson.

Serialization currently only works on public fields. However, the long-term plan is to use properties too and give configuration options. Field names are case sensitive. Take the following class as an example:
     
    TPerson = class(TObject)
    public 
      (* Field names match the JSON field names, including case *)
      id: Integer;
      name: String;
      email: String;

      (* Static constructor *)
      class function NewFrom(Id: Integer; Name, EMail: String): TPerson;
    end;

Would map to the following JSON:

    {
      "id": 12345,
      "name": "David Example",
      "email": "david.example@example.com"
    }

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

