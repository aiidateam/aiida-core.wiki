# Table of contents

 * [Migrating the data types](#migrating-the-data-types)
 * [Migrating `JobCalculation` to `CalcJob`](#Migrating-JobCalculation-to-CalcJob)
 * [Migrating the `Parser`](#migrating-the-parser)

# Migrating the data types

## 1 Run plugin migrator
Before you actually start modifying imports of AiiDA objects, please run [AiiDA plugin migrator](https://github.com/aiidateam/aiida-plugin-migrator) (click on the link to find the instructions) that will take care of some tedious & boring changes that needs to be performed.

## 2 Make sure the imports are correct.
Here is a list of some frequent import changes that you may use in your plugin:

replace:
```
from aiida.common.datastructures import CalcInfo, CodeInfo
from aiida.common.exceptions import InputValidationError
```
with:
```
from aiida.common import CalcInfo, CodeInfo, InputValidationError
```

replace:
```
from aiida.orm.data.structure import StructureData
from aiida.orm.data.parameter import ParameterData
from aiida.orm.data.singlefile import SinglefileData
from aiida.orm.data.remote import RemoteData
```
with:
```
from aiida.orm import Dict, SinglefileData, StructureData, RemoteData
```

# Migrating `JobCalculation` to `CalcJob`

## 1. Subclass from `aiida.engine.CalcJob` instead of `JobCalculation` 
You can keep the name of your sub class. Make also sure that it is imported correctly.

replace:
```
from aiida.orm.calculation.job import JobCalculation
```
with:
```
from aiida.engine import CalcJob
```

## 2. Remove `_init_internal_param` method
Instead of using `_init_internal_param` you should specify the default variables as a class variables:
```
def _init_internal_params(self):
    super(SomeCalculation, self)._init_internal_params()
    self._INPUT_FILE_NAME = 'aiida.inp'
```
should be replaced with class variable definition:
```
class SomeCalculation(CalcJob):
...
    _DEFAULT_INPUT_FILE = 'aiida.inp'
```
Which can further be accessed through: `cls._DEFAULT_INPUT_FILE` or `self._DEFAULT_INPUT_FILE`

## 3. Replace `use_methods` with the `define` class method.
The `define` method works exactly as for `WorkChains`, for detailed explanation see its [documentation](https://aiida-core.readthedocs.io/en/provenance_redesign/concepts/workflows.html#workchains)

In short the `define` method looks like the following:

    @classmethod
    def define(cls, spec):
        super(SomeCalcJob, cls).define(spec)
        spec.input('some_input', valid_type=orm.Int, help='A simple imput')

For example, if you had the following use method:

    @classproperty
    def _use_methods(cls):
        return {
            'structure': {
                'valid_types': StructureData,
                'additional_parameter': None,
                'linkname': 'structure',
                'docstring': 'the input structure',
            }
        }

This would translate to:

    @classmethod
    def define(cls, spec):
        super(SomeCalcJob, cls).define(spec)
        spec.input('structure', valid_type=StructureData, help='the input structure')


For use methods that used the `additional_parameter` keyword, the `CalcJob` process spec provide input namespaces.
For example, consider the following use method definition:

    @classproperty
    def _use_methods(cls):
        return {
            'structure': {
                'valid_types': UpfData,
                'additional_parameter': 'kind',
                'linkname': 'pseudos',
                'docstring': 'the input pseudo potentials',
            }
        }

This can be translated to the new process spec as follows:

    @classmethod
    def define(cls, spec):
        super(SomeCalcJob, cls).define(spec)
        spec.input_namespace('pseudos', valid_type=UpfData, help='the input pseudo potentials', dynamic=True)

Note the `dynamic=True` keyword which is essential. This let's the engine know that the namespace can receive inputs that are not yet explicitly defined, because at the time of definition we do not know how many or under which keys the `UpfData` will be passed.

Note: all input ports that are defined through `spec.input` are required by default. If you want to define an optional port, use `required=False` as a keyword in the `spec.input` call

Note: some inputs are pre-defined by CalcJob class. Please check [here](https://github.com/aiidateam/aiida_core/blob/059e326dbe8c10c78615417fa0bbafb0099eab02/aiida/engine/processes/calcjobs/calcjob.py#L45) to get the full list of default inputs.

## 4. Change the name and signature of the method `_prepare_for_submission`
The name has change to `prepare_for_submission` and the signature is as follows:

    def prepare_for_submission(self, folder):
        """Create the input files from the input nodes passed to this instance of the `CalcJob`.

        :param folder: an `aiida.common.folders.Folder` to temporarily write files on disk
        :return: `aiida.common.datastructures.CalcInfo` instance
        """

## 5. Changes in the implementation of `prepare_for_submission`.
The first big change is that as you saw in the previous point, the inputs are no longer passed in as a dictionary.
Instead, these can be retrieved through `self.inputs`.
If you are already familiar with `WorkChains`, this works exactly the same.
The inputs will already have been validated, which means that if the spec defined the inputs as required, it is a guarantee that the input will be present in the attribute dictionary returned by `self.inputs`.
So remove all the custom validation for presence and type in the implementation of `prepare_for_submission`.
For example, if the spec defines an input `structure` of type `StructureData` that is required, do *not* do the following:

    try:
        structure = inputdict.pop('structure')
    except KeyError:
        raise InputValidationError('No structure was passed in the inputs')

    if not isinstance(structure, StructureData):
        raise InputValidationError('the input structure should be a StructureData')

Instead, to get the structure you can simply get it:

    structure = self.inputs.structure

The exception is of course for input ports that are *not* required *and* do not specify a default.
In that case you will have to check for the presence of the key in the dictionary.

    @classmethod
    def define(cls, spec):
        super(SomeCalcJob, cls).define(spec)
        spec.input('optional', valid_type=Int, required=False, help='an optional input')

    def prepare_for_submission(self, folder):
        if 'optional' in self.inputs:
            optional = self.inputs.optional
        else:
            optional = None

## 6. Changes in file management and defining the `CalcInfo` datastructure
When constructing the `local_copy_list` to be added to the `CalcInfo` datastructure, sometimes one wants to add the content of a `SinglefileData`.
Typically this was done as follows:

    single_file = SinglefileData()
    local_copy_list = [(single_file.get_file_abs_path(), os.path.join('some/relative/folder', single_file.filename)]

However, this is currently no longer possible as the `get_file_abs_path` method has been removed. (By extension this is also true for sub classes like `UpfData`, `CifData` etc.)
The structure of the `local_copy_list` has changed to accommodate this and you can now do:

    single_file = SinglefileData()
    local_copy_list = [(single_file.uuid, single_file.filename, single_file.filename)]

Each tuple in the `local_copy_list` should have length 3, where the first element is the UUID of the node (`SinglefileNode` or `FolderData`), the second element is the relative filepath within the node repository (for the `SinglefileData` this is given by its `filename` attribute) and the final element is the relative path where the file should be copied in the remote folder that is being used for the execution of the `CalcJob`.


## 7. Defining metadata inputs on the spec
The standard input and output filenames as well as the default parser can be defined through the `spec`:

    class SomeCalcJob(engine.CalcJob):

        # Default input and output files
        _DEFAULT_INPUT_FILE = 'aiida.in'
        _DEFAULT_OUTPUT_FILE = 'aiida.out'

        @classmethod
        def define(cls, spec):
            super(SomeCalcJob, cls).define(spec)
            spec.input('metadata.options.input_filename', valid_type=six.string_types, default=cls._DEFAULT_INPUT_FILE, non_db=True)
            spec.input('metadata.options.output_filename', valid_type=six.string_types, default=cls._DEFAULT_OUTPUT_FILE, non_db=True)
            spec.input('metadata.options.parser_name', valid_type=six.string_types, default='quantumespresso.pw', non_db=True)

Note that the `parser_name` key will be used by the engine to load the correct parser class after the calculation has completed.
In this example, the engine will call `ParserFactory('quantumespresso.pw')` which will load the `PwParser` class of the `aiida-quantumespresso` package.

## 8. Restarting from a previous calculation
There are two ways of restarting from a previous calculation. The first way would be to make a symlink from the folder with previous calculation. The advantage of this approach is that it is fast (copying files is not performed, only symlink is created). The disadvantage of this approach is that it is not always applicable. You cannot do this if the parent calculation was run on a different machine. Also, if your new calculation may modify the input data - you shouldn't use this approach either.

To implement this approach modify the old way of doing it:
```
if parent_calc_folder is not None:
    comp_uuid = parent_calc_folder.get_computer().uuid
    remote_path = parent_calc_folder.get_remote_path()
    calcinfo.remote_symlink_list.append((comp_uuid, remote_path, self._DEFAULT_PARENT_CALC_FLDR_NAME))
```
To the new one:
```
if 'parent_calc_folder' in self.inputs:
    comp_uuid = self.inputs.parent_calc_folder.computer.uuid
    remote_path = self.inputs.parent_calc_folder.get_remote_path()
    calcinfo.remote_symlink_list.append((comp_uuid, remote_path, self._DEFAULT_PARENT_CALC_FLDR_NAME))
```

In case you want to run the calculation on a different machine or you are afraid that the old data could be modified by a new run -- you should copy the entire folder. The disadvantage of this approach is that (a) it requires some time to copy the data (b) and it increased the usage of disk space. To implement this in your plugin you should:
```
...
```

# Migrating the `Parser`
## 1. Change the name and signature of the method `parse_from_retrieved`
The method has changed name from `parse_from_retrieved` to `parse` and the signature of `parse` is now `parse(self, **kwargs)`.

## 2. Accessing the raw output files retrieved by the engine
To get the `FolderData` node with the raw data retrieved by the engine, use the following:

    try:
        output_folder = self.retrieved
    except exceptions.NotExistent:
        return self.exit_codes.ERROR_NO_RETRIEVED_FOLDER

## 3. Signalling the result of parsing
As you can see in the above example, the return signature of the `parse` function has also changed.
One used to return a boolean and a tuple to indicate parsing successfullness and the parsed nodes that should be attached as outputs.
In the new parser, one should return *nothing* or an instance of `aiida.engine.ExitCode` to indicate that the calculation and/or parsing failed.
One can construct an `ExitCode` very easily and return it, for example:

    def parse(self, **kwargs):
        if some_error:
            return aiida.engine.ExitCode(418)

What number to use is up to the developer, but it is advised to not define them in the parser, but rather on the `CalcJob` class.
Just as the `WorkChain` the spec of a `CalcJob` allows you to define exit codes like so:

    class SomeCalcJob(engine.CalcJob):

        @classmethod
        def define(cls, spec):
            super(SomeCalcJob, cls).define(spec)
            spec.exit_code(100, 'ERROR_NO_RETRIEVED_FOLDER', message='The retrieved folder data node could not be accessed.')

In the parser, these exit codes can then easily be referenced to be returned as shown in the earlier example:

    def parse(self, **kwargs):
        if some_error:
            return self.exit_codes.ERROR_NO_RETRIEVED_FOLDER

This will tell the engine that `CalcJob` failed and it will set the exit status to the integer defined by the exit code on the process specification.

## 4. Adding output nodes to the calculation
Instead of returning a tuple of outputs at the end of the parser function, one can use the function `self.out` at anytime during the `parse` function to attach an output to the `CalcJobNode` that represent the execution of the `CalcJob` class.
For example, calling the following:

    output_results = {'some_key': 1}
    self.out('results', Dict(dict=output_results))

Will add a `Dict` node as an output with the label `results`.

Since the `CalcJob` is expected to produce some outputs, it is a best practice to also define those on the process spec.
At the end of the parsing these will be validated.
Like inputs, an output can both be required or not.
If a required output is missing after parsing, the calculation will be marked as failed.

    @classmethod
    def define(cls, spec):
        super(SomeCalcJob, cls).define(spec)
        spec.ouput('results', valid_type=Dict, required=True, help='the results of the calculation')
        spec.ouput('structure', valid_type=StructureData, required=False, help='optional relaxed structure')

## 5. Accessing the `CalcJobNode` itself from the parser
To access the `CalcJobNode` to access any of the input nodes, you can use the property `self.node`.