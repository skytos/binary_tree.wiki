Welcome to the binary_tree wiki!

>  require './tree'

>  require 'benchmark'

>  t=Tree.new;(1..5000000).to_a.shuffle.each {|x| t.insert(x)}

>  puts Benchmark.measure {t.each{}}

>  a=(1..5000000).to_a

>  puts Benchmark.measure {a.each{}}
